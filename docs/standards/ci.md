# CI Pipeline

All checks run automatically on pull requests targeting `dev` or `main`, and on
every push to `main`.

```text
pull_request (dev, main) ──┐
push         (main)      ──┼──▶  CI
workflow_dispatch        ──┘
```

Both `dev` and `main` are protected by an active ruleset that requires a pull
request, requires all ten jobs below, and requires the branch to be up to date
before merging. `main` also requires the IaC config scan of `trivy.yml`. Its image
CVE scan runs on a pull request into `main` as well and shows what the change
brings, but a finding in an upstream image does not block the merge
([DEC-079](../../.ai/decisions.md#dec-079)). Neither ruleset has a standing bypass actor, so the pull-request
run is what decides whether a change can land on either branch.

That is why `dev` has no post-merge run: the branch had to be current, so the
pull-request run already tested the integration that lands, and a second run
would repeat it. `main` keeps its push run anyway: it checks the actual commit
that lands rather than a pull-request merge preview, which matters for job 1
when a pull request is squashed or rebased: the commit that lands is new and
was never itself scanned. A merge commit is left out of that scan
(`--no-merges`); its content is what the pull request's own commits brought,
which the pull-request run already scanned. The extra cost is accepted on the
branch that is published, tagged and released from.

There is no nightly (or any other) schedule on this workflow. All ten jobs are
deterministic checks of the current git tree — none makes a network call or
depends on elapsed time — so a run against a tree that already passed them
produces no new evidence, and the ruleset above means no tree reaches either
branch without having passed them first. `workflow_dispatch` stays available
for an ad hoc re-run. Contrast this with `trivy.yml`, `codeql.yml` and
`scorecard.yml`, which keep a weekly schedule on top of their change-triggered
runs: they verify state that can change independent of a commit here (newly
published CVEs, updated CodeQL query packs, external Scorecard inputs), which
is exactly the case a schedule is for.

A superseded run on the same open pull request is cancelled — the newer commit
is the one that should be checked, and the concurrency group is scoped so this
can never cancel the push run on `main` or a manual dispatch.

CodeQL runs on pull requests to both branches and reports its findings. It is
deliberately **not** a required check and does not block a merge.

---

## Jobs

### 1 — Secret scan (`gitleaks`)

Runs [gitleaks](https://github.com/gitleaks/gitleaks) with its default rules
(`.gitleaks.toml` extends them) to detect accidentally committed credentials —
API keys, passwords, tokens, private keys. It scans the added lines of commit
diffs, not commit messages.

What a run covers depends on the event:

| Event | Commits scanned |
|---|---|
| Pull request | the pull request's own commits on its first-parent line, merges excluded |
| Push to `main` | the pushed commits on the first-parent line, merges excluded |
| `workflow_dispatch` | the whole history of every fetched ref (`git log --all`, `fetch-depth: 0`) |

A full-history scan therefore runs only on a manual dispatch. Single findings
excluded by design are listed by fingerprint in `.gitleaksignore`. One pattern that
recurs in generated files — the image reference `valkey/valkey:<tag>`, where
"key" ends the word "valkey" — is allowed in `.gitleaks.toml` for that rule only.

There is no scheduled full scan, on purpose. Every commit that lands passes the
pull-request scan, the history does not change afterwards, and the rules change
only when the action's pinned gitleaks version does — a scan on a timer would
repeat the same rules over the same history. A full scan answers a new question
in two cases, and runs then (`workflow_dispatch` on `dev`): after a
`gitleaks-action` update, and before a release ([Release Chain](../maintenance.md#release-chain)).
Content that exists only in a merge commit — a conflict resolution — is outside
both scans, because `git log -p` shows no diff for a merge.

A second step in the same job fails on the two kinds of private detail a
pattern can find in the tracked files: a workstation path (`/Users/<name>/`)
and a password-manager reference (`op://`). Real domains and addresses have no
pattern; [`commit-rules.md`](commit-rules.md#public-content) covers them.

**Blocks merge:** yes  
**Tool:** `gitleaks/gitleaks-action@v3`, gitleaks 8.24.3

---

### 2 — Compose validation

Runs `docker compose config --quiet` once per stack directory, over every
directory `python3 scripts/ci/check-structure.py --list` reports. That is the
single discovery in this repository; jobs 2 and 3 and `check-baseline.py` all use
it, so a split-compose fragment is validated like every other compose file.

Validation is per directory rather than per file because a split-compose
fragment does not stand alone: `apps/seafile/seadoc.yml` declares a service that
depends on `db`, which lives in `seafile-server.yml`. Running inside the directory
also picks up `COMPOSE_FILE` from the `.env`, so what parses is what the operator
starts.

Before validation, any `.env.example` in the same directory is temporarily
copied to `.env`, and every secret the compose file requires with `${VAR:?…}` —
it ships empty — is filled with a stand-in value, as an operator fills it before
the first start. Variable substitution then fails only on a real gap.

**What it catches:** YAML syntax errors, unknown keys, missing required variables,
invalid volume/network references.  
**Blocks merge:** yes

#### Opt-in overlay variants

A second step runs `scripts/ci/check-overlays.py --require-docker`. The discovery
above deliberately excludes overlays — a file applied *on top of* a stack, such as
`activitypub.yml` or `network-host.yml` — because they are not part of the stack
and several are alternatives to one another.

Each overlay is instead validated as its own deployment variant: `docker compose
config` merges the stack with that one overlay, and the result is judged. Merging
through Compose rather than in YAML is the point — the merge rules differ per key,
and `!reset` / `!override` change them again, so an approximation would disagree
with what an operator runs.

Every overlay is merge-validated, including one that only redefines networks. The
mandatory baseline is then applied to the services the overlay **adds or
changes**; services it leaves alone are already covered by the canonical run, and
an overlay that changes none is proved to resolve without inventing service checks
it could never fail. That split is what catches a patch-only overlay — a block
with no image, which adds no service and reads as harmless — handing an existing
service the Docker socket, setting `privileged: true`, or clearing its memory
ceiling.

Local runs without Docker report that they could not run and exit 0;
`--require-docker` in CI turns that into a failure.

**What it catches:** a merge Compose refuses (including an overlay patching a
service the stack does not define), an added service outside the baseline, and an
existing service the overlay weakens.  
**Blocks merge:** yes

---

### 3 — Structure check

| Check | Rule |
|---|---|
| README + .env.example | Every stack directory the discovery reports has both files |

Tag pinning is job 6's rule, which also refuses major-only tags.

**Blocks merge:** yes

---

### 4 — Security baseline

Runs `scripts/ci/check-baseline.py` — a custom Python/PyYAML script that
validates every compose file against the rules in
[`docs/standards/security-baseline.md`](security-baseline.md).

#### Rules checked

| Level | Rule | What triggers it |
|---|---|---|
| **FAIL** | `no-new-privileges` missing | Service lacks `security_opt: [no-new-privileges:true]` |
| **FAIL** | `privileged: true` | Any service with privileged mode enabled |
| **FAIL** | `cap_add: ALL` | Undoes `cap_drop: ALL`; no exception path, like `privileged` |
| **FAIL** | Direct Docker socket mount | `/var/run/docker.sock` mounted outside an exception |
| **WARN** | `network_mode: host` | Container shares the host network namespace |
| **WARN** | `pid: host` | Container shares the host PID namespace |
| **WARN** | Capability outside `CAP_BASELINE` | Anything but the seven routine ones — see `security-baseline.md` |
| **WARN** | `devices:` | A host device handed to a container |

The same job runs `scripts/ci/check-crowdsec-config.py --templates`. It renders
`core/traefik` into a scratch copy three times — with the shipped `.env.example`,
then with `CROWDSEC_BOUNCER_ENABLED=true`, `crowdsec-bouncer.yml` in
`COMPOSE_FILE` and a placeholder key file, then with the switch off again over
that render — and parses each result: the shipped default yields no plugin and no
`crowdsec-*` middleware; the switch yields the plugin plus both middlewares, each
naming the key file the overlay mounts and holding no key; switching off removes
both. It needs `envsubst`, which the runner image provides.

`FAIL` blocks the pipeline. `WARN` is reported in the Job Summary but does not block.

#### GitHub Actions Job Summary

The script writes a Markdown summary to `$GITHUB_STEP_SUMMARY` after every run.
It contains two tables:

- **Violations** — every FAIL and WARN with file, service, rule, and detail
- **Accepted exceptions** — every documented exception with its full three-field
  justification (see below)

---

## Adding a new exception

Deviations from the baseline rules are allowed when they are reviewed and
explicitly documented. **Never suppress a finding silently.**

Open `scripts/ci/check-baseline.py` and add an entry to the appropriate table:

| Table | Use for |
|---|---|
| `SOCKET_EXCEPTIONS` | Direct `/var/run/docker.sock` mounts |
| `NO_NEW_PRIVILEGES_EXCEPTIONS` | Missing `no-new-privileges:true` |
| `HOST_MODE_EXCEPTIONS` | `network_mode: host` or `pid: host` |
| `CAP_ADD_EXCEPTIONS` | A capability outside `CAP_BASELINE` |
| `DEVICE_EXCEPTIONS` | A `devices:` entry |

### Required fields

Every exception entry must carry all three fields:

```python
"your-service-name": {
    "reason":       "Why the control cannot be applied to this service.",
    "alternatives": "What other mitigations or approaches were evaluated and why they were rejected.",
    "risk":         "Explicit statement that the risk is accepted, and why it is acceptable or low.",
},
```

### Example

```python
NO_NEW_PRIVILEGES_EXCEPTIONS: dict[str, dict[str, Exception]] = {
    "apps/myapp": {
        "app": {
            "reason":       "The entrypoint sets file ownership at first run — no-new-privileges "
                            "prevents the setuid calls this requires.",
            "alternatives": "A custom entrypoint that pre-creates directories was evaluated but "
                            "would need to be maintained across every image update.",
            "risk":         "Accepted — medium risk, mitigated by network isolation. The container "
                            "has no direct internet exposure.",
        },
    },
}
```

The key is the **relative path to the directory** containing `docker-compose.yml`
(e.g. `apps/myapp`, not `apps/myapp/docker-compose.yml`).

**Blocks merge:** yes, on `dev` and on `main`.

---

### 5 — Sentinel value check

Fails when a committed `.env` still contains `__REPLACE_ME__` — a placeholder that
reached the repository is a configuration nobody filled in.

**Blocks merge:** yes

---

### 6 — Canonical structure

Runs `scripts/ci/check-structure.py`. Severity is per rule rather than per
category. These fail, among others:

| Rule | What triggers it |
|---|---|
| `latest-tag` | a `:latest` or major-only tag |
| `plaintext-secret` | a password, secret or token with a real value in `.env.example` |
| `placeholder-secret` | a credential left as `__REPLACE_ME__` — a secret ships empty, and the compose file requires it with `${VAR:?Set VAR in .env}` |
| `public-default` | an `access-public` default whose auth posture is not `public` and which carries no `# public by design: <reason>` line — a stack ships closed |
| `auth-posture` | an `*_TRAEFIK_AUTH` variable without a `# auth posture:` line, a posture that does not fit the value, or `none` behind an open access policy |
| `internal-port` | a published port on a service whose networks are all `internal: true` — Docker binds nothing for it |
| `db-exposed` | a datastore on `proxy-public` or with a host port |
| `gitignore-gap` | a `.gitignore` that does not cover `.env`, `.secrets/` or `volumes/` |
| `no-resources`, `no-swap-policy` | a service without memory and pids limits, or a memory limit without `memswap_limit` |
| `burst-exposure` | a whole-first-load rate-limit bucket behind an open access policy |

The full list, with the warnings, is the checker's docstring.

The tag rule reads **every committed `*.env*.example` file in a stack**, not just
`.env.example`, and matches both pinning styles — `<NAME>_TAG` and the whole
reference in `<NAME>_IMAGE`, so `APP_IMAGE=x:latest` fails like `APP_TAG=latest`.
Someone evaluating a stack from the local path is the person least able to tell
which version they ended up running. The structural rules —
section order, `COMPOSE_PROJECT_NAME` first — still describe `.env.example`
alone, because they describe that file's shape rather than reproducibility.

`missing-network-label` fails on a service with `traefik.enable=true` and no
`traefik.docker.network` label: without it Traefik takes a random network of the
container, and the route lands on the internal network in some reloads (measured
2026-10-31, two of six). `port-no-host-address` fails on a published port without a
host address — it listens on every address of the host, IPv4 and IPv6; the stacks
that did so before the rule are listed in the checker with their reason and warn
until each binds its port.

`local-pin-drift` fails when a stack's local file pins a different version of an
image its production file also pins. It joins on the image repository, so a
local stack that deliberately runs a *different* image is never compared. The
rule is in [`compose-structure.md`](compose-structure.md); it needs a checker
because a local file's pin drifts behind production unnoticed when nothing
compares the two. A missing healthcheck
and `env_file:` are reported as warnings. That every service states its limits is
enforced; the values follow
[`compose-structure.md`](compose-structure.md#block-rules).

**Blocks merge:** yes, on FAIL rules only

---

### 7 — Status model

Five generated views, each checked against the files that own it.

`scripts/ci/lifecycle-report.py --check` fails when `LIFECYCLE.md`,
`lifecycle.json` or a stack README's findings block is stale against its sources
— the stack folders, `upstream-status.json` and the rehearsal log — or when a
stack with findings has no `## Open findings` section. A stack carries no state
to claim (DEC-080).

`scripts/ci/sovereignty-report.py --check` fails when a stack states no licence
or origin, or when `sovereignty.json` is stale.

`scripts/ci/security-coverage.py --check` fails when `docs/security-coverage.md`
no longer matches the compose files it is counted from: a stack that lands moves
every denominator, so the figures are counted rather than typed.

`scripts/ci/site-catalogue.py --check` fails when a stack has no `Domain` or
`Role` in its `UPSTREAM.md`, when a catalogue entry names a stack that no longer
exists, or when `catalogue.json` is stale. The staleness half now also covers each
stack's operational footprint, which is derived from its compose files rather than
recorded anywhere, so adding a database to a stack updates its catalogue entry or
fails the check. It also rejects a stack whose `UPSTREAM.md` does not
state its W8 research state — a date or `not yet` — which is what stops a new stack
entering the repository with that state unsaid, and rejects a licence or edition
fact that does not name its source and the date it was checked, or a commercial
model outside the recorded vocabulary — those facts are read from upstream's terms rather than derived, and
an unsourced one would be a claim this repository cannot stand behind. This is what keeps the operator site
from falling behind the repository: a stack cannot land in `dev` while being
absent from the site's catalogue.

`scripts/ci/decision-register.py --check` fails when the register at the top of
`.ai/decisions.md` no longer matches the ID headings and field lines of its
entries, when a field line uses a word outside the vocabulary the script's
docstring states, or when a relation names a decision no entry carries. The
register keeps three questions apart per decision — decided, implemented,
verified — and is a presentation of the entries, never a second owner. Every
entry carries an ID heading and the three field lines; one without them fails
the check.

**Blocks merge:** yes

---

### 8 — Checker coverage

Runs `scripts/ci/check-coverage.py`. Inverts the question every other job asks —
not "does this stack comply?" but "is there content nothing looks at?".

A directory counts as covered when either the structure checker enumerates it or
the lifecycle report includes it. Neither alone suffices: the structure checker
keys on compose files and cannot see a host-installed component, while the
lifecycle report covers that component but verifies nothing about its tags or
secrets.

| Level | Rule | What triggers it |
|---|---|---|
| **FAIL** | `unchecked-dir` | A directory under a stack root holds tracked files and neither checker enumerates it |
| **FAIL** | `unknown-root` | A tracked top-level directory is neither a stack root nor a declared non-stack area |
| **FAIL** | `unlisted-stack` | A stack its category `README.md` does not link |
| **WARN** | `structure-blind` | Covered by the lifecycle report only — no compose file, so tags and secrets are verified by hand |

Adding a new top-level category therefore fails CI until the category is either
added to a checker's roots or declared in `NON_STACK_ROOTS` with the reason, so
no stack can sit outside every check.

**Blocks merge:** yes, on `dev` and on `main`.

---

### 9 — Docs QA

Four checks over the documentation:

| Check | Command | Scope |
|---|---|---|
| Markdown style | `npx markdownlint-cli2` | every tracked Markdown file |
| Internal links and anchors | `scripts/ci/check-links.py` | relative paths and heading anchors — external URLs fail for reasons unrelated to the commit and are excluded |
| Prose register | `scripts/ci/check-prose.py --hints` | every tracked Markdown file |
| Checker regression tests | `python3 -m unittest discover -s scripts/ci` | every checker's own behaviour, one `test_*.py` per script |

The regression tests do not read the Docker daemon of the machine they run on.
Every test that runs `core/traefik/ops/scripts/validate.sh` passes it
`scripts/ci/no_daemon.py`'s environment — no daemon in reach, the client-only
`docker compose config` still available — and a test about daemon state hands it a
stub that answers for the daemon. A check against a live daemon is a step of its
own and says so: `check-overlays.py --require-docker` (§2).

#### What the prose check blocks

A phrase from the [writing-style](writing-style.md) list anywhere in a
reader-facing file — the root documents, every stack `README.md` and everything
under `site/`. That inventory is clear, so the gate runs over the whole
repository rather than over a diff.

Maintainer files report the same findings as warnings and do not block. A
findings log or an audit records how something was established, including the
wording of the finding it quotes, and its subject is that record.

Prose is matched per unit, not per line: a paragraph, a list item or a block
quote is joined before the phrase list is applied, so a phrase split by an
ordinary line wrap is found. A heading, a table row, a fenced block and a blank
line end the unit, so no phrase is assembled from text the author kept apart.

`--changed-only --base <ref>` remains available for local review of a single
change. The checker matches phrases; whether a paragraph belongs to the purpose
of its section is [the relevance test](documentation-workflow.md#the-relevance-test),
which no checker can perform and which stays a review step.

**Blocks merge:** yes, on `dev` and on `main`.

---

### 10 — Workflow supply chain

Runs `scripts/ci/check-workflows.py` over `.github/workflows/`. A workflow is
build infrastructure with write access to the repository, so it is checked the
way the stacks are.

Three rules:

| Rule | What triggers it |
|---|---|
| Action pinned to a mutable ref | `uses:` naming a tag or branch instead of a commit SHA — a tag can be moved to different code after review |
| SHA without a version comment | a pinned SHA with no `# vX.Y.Z` beside it, which leaves nobody able to tell which release is pinned or when it aged |
| Workflow without `permissions:` | no explicit token scope, so the job inherits the repository default rather than stating what it needs |

**Blocks merge:** yes, on `dev` and on `main`.

---

## Outside the ten — `Cloudflare ranges`

`.github/workflows/cloudflare-ips.yml` runs `scripts/ci/check-cloudflare-ips.py
--online`: it fetches Cloudflare's published IPv4 and IPv6 lists and compares them
with `core/traefik/ops/cloudflare-ips.txt`, the senders whose forwarded headers
the Traefik entrypoints trust. A range Cloudflare added and the file lacks leaves
traffic from that edge without a trusted client address; a range the file carries
and Cloudflare dropped trusts a stranger. It runs weekly, on manual dispatch, and
on a pull request that touches the file or the script.

It makes a network call, which is why it is a workflow of its own and not one of
the ten: a scheduled run can fail for a reason unrelated to any commit. The
offline half — every entry parses, none is repeated, both families present —
runs inside job 4 on every pull request.

**Blocks merge:** no.

---

## Outside the ten — `Trivy` and `Stack status`

`.github/workflows/trivy.yml` runs on a pull request into `main`, on a push to
`main`, weekly (Monday 04:00 UTC) and on manual dispatch. Only the IaC config scan
runs on all four; the image scan and the stack status run weekly and by hand, and
show as skipped otherwise ([DEC-081](../../.ai/decisions.md#dec-081)).
[Version Chain](../maintenance.md#version-chain) step 7 says when their data is
committed.

- **IaC config scan** — `trivy config` over the repository, results to the GitHub
  Security tab. A finding does not fail the job. Required on `main`.
- **Image CVE scan** — every image `scripts/ci/list-images.sh` finds through
  `check-structure.py --list`. It counts CRITICAL and HIGH findings with a published
  fix (`--ignore-unfixed`); a finding without one is not counted, which does not make
  it safe to ignore. Not a required check.
  - A finding in an upstream image blocks nothing
    ([DEC-079](../../.ai/decisions.md#dec-079)). `scripts/ci/trivy-gate.py` names
    every CRITICAL finding that `.trivy-baseline.json` does not record. The baseline
    is keyed by image repository, not by tag, so a moved pin shows only what is new;
    `trivy-gate.py --prune` removes what the scan no longer finds.
  - The job fails only on the repository's own errors: an exception without its
    reason, an unreadable report, an image with neither a report nor a recorded
    failure.
  - Pulls are anonymous. An image that cannot be scanned is named with Trivy's
    reason, never counted as clean; `.trivy-baseline.json` can acknowledge one with a
    reason. A registry that is a gateway in front of Docker Hub is limited by the
    gateway's shared quota (`apps/n8n/UPSTREAM.md`).
  - Each image has its own JSON report in the `trivy-image-scan-results` artifact.
    The job page (`scripts/ci/trivy-summarize.py`) shows the images discovered,
    scanned and not scanned, the totals, the images with the most CRITICAL findings
    and the CVEs repeated across the most images.
  - The vulnerability database is cached per UTC day. Trivy still decides whether the
    copy is too old.
- **Stack status** — after the image scan, `scripts/ci/upstream-status.py` writes per
  stack the pin and its release date, the newest upstream release, an archived or
  quiet upstream and the findings at the pin. On `main` the table replaces the body of
  the pinned issue labelled `stack-status`; the `stack-status` artifact holds the data
  as `upstream-status.json`. A tag that cannot be compared and a source that does not
  answer read as not determinable, never as current. It decides nothing and commits
  nothing.

Locally built images (`*-local:*`) are not pulled and therefore not scanned
([`custom-application.md`](custom-application.md#what-verifies-this-and-what-does-not)).

**Blocks merge:** the IaC config scan on `main`; nothing else.

---

## Running locally

```bash
# Install dependency (once)
pip install pyyaml

# Run from the repo root
python3 scripts/ci/check-baseline.py
python3 scripts/ci/check-cloudflare-ips.py          # add --online to compare with cloudflare.com
python3 scripts/ci/check-structure.py
python3 scripts/ci/lifecycle-report.py --check
python3 scripts/ci/security-coverage.py --check
python3 scripts/ci/check-coverage.py

# What the Docs QA prose gate will see — uncommitted work included
python3 scripts/ci/check-prose.py --changed-only --base HEAD
```

Output:

```text
  ✓ <n> files checked, no violations

  <n> files  ·  0 failures  ·  0 warnings  ·  <n> skipped
```

Failures print the file, service, rule, and remediation hint.
Skipped entries are documented exceptions — run with the script open to
see the full justification for each.

---

## Workflow file

`.github/workflows/ci.yml`
