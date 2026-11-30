# Maintenance Process

This document operates one level above the repository content. It defines **how the project maintains quality over time** — not what the standards are (those live in `docs/standards/`), but when and how they are applied, verified, and kept current.

The repository has three kinds of truth:

- **Standards** — what correct looks like (`docs/standards/`)
- **State** — what exists right now (files, READMEs, CHANGELOG)
- **Process** — how state is kept aligned with standards (this document)

During active development it is easy to add an app, update a standard, or bump a version without updating everything that depends on it. These gaps accumulate silently. The chains below make the dependencies explicit: when X changes, these are the files that need to be checked.

No chain needs to be run in full every time. Run only what the trigger requires.

---

## File Map — Single Source of Truth

Each changing fact has exactly one **canonical owner** — the source that defines it. When two files disagree, the canonical owner wins and the mirror is corrected. Which role keeps a file current is a separate question, answered under [Maintenance responsibility](#maintenance-responsibility).

Four models describe documentation in this repository, each answering one question. This File Map answers **which source owns a changing fact**. [`standards/documentation-workflow.md`](standards/documentation-workflow.md) answers **what a document or section is for, and when it has to be updated**. [`standards/writing-style.md`](standards/writing-style.md) answers **how the content is written** once it belongs. [`../.ai/domains/documentation.md`](../.ai/domains/documentation.md) is a short operative summary of all three for a working session, and is never a canonical owner.

| Information | Canonical owner | Mirrors / references it |
|---|---|---|
| What a stack shows, and who owns each fact | `docs/standards/status-model.md` | `LIFECYCLE.md`, the site catalogue |
| Per-stack facts — pin, upstream releases, findings, last test, restore | the per-stack sources in [`standards/status-model.md`](standards/status-model.md#who-owns-which-fact) — `.env.example`, `upstream-status.json`, `Last verified`, the rehearsal log | `LIFECYCLE.md`, the site data and the findings block in each stack README, *generated* by `scripts/ci/lifecycle-report.py` and never hand-edited; the root README links to `LIFECYCLE.md` |
| App location (category) | Directory structure | README tables |
| Shipped work | `CHANGELOG.md` | — |
| Direction / planned work | `ROADMAP.md` | Category READMEs reference, do not duplicate |
| Compose standards, and every rule that carries a value — resource limits and their derivation | `docs/standards/compose-structure.md` | Every `docker-compose.yml`; `security-baseline.md` references it |
| Env standards | `docs/standards/env-structure.md` | Every `.env.example` |
| Image provenance — where a deployable image comes from, and what pins it | `docs/standards/custom-application.md` | `business/vikunja` (in-repo build), `apps/caldiy/UPSTREAM.md` (external pipeline) |
| Secret generation, handling and rotation | `docs/standards/secrets.md` | `env-structure.md` references it; every stack's setup steps |
| Application recovery once data is restored | `docs/standards/restore.md` | `backup/borgmatic/RESTORE.md` and the stack READMEs that cross-link it |
| Taking a deployment into production and keeping it there — release selection, deployment order, blueprint updates as against image updates, rollback, release identity | `docs/standards/deployment-lifecycle.md` | `README.md` Getting started; this file is its maintainer-side counterpart |
| Files a stack installs outside the checkout — the manifest format, the three ways of comparing, the states `overview.sh --host` reports | `docs/standards/host-files.md` | each stack's `ops/host-files.manifest` and the install step in its README |
| Local test stack — shape, header, which stacks get one | `docs/standards/compose-structure.md` | Every `docker-compose.local.yml` and `.env.local.example`; `apps/_reference/` is the worked example |
| Security rules that are on or off — privileges, capabilities, secrets, socket access, network isolation | `docs/standards/security-baseline.md` | Every service in every compose |
| Naming conventions | `docs/standards/naming-conventions.md` | Every compose, env, container name |
| A symptom and its fix — a failure seen in this blueprint | `TROUBLESHOOTING.md` | Stack READMEs and `UPSTREAM.md` reference a numbered entry |
| The layer-by-layer debugging method and command reference | `docs/standards/troubleshooting.md` | — |
| Architecture decisions | `docs/architecture.md` | Category READMEs may summarise |
| A decision — its state, where it was applied and how it was verified | `.ai/decisions.md` — the entry's ID heading and field lines | the register at the top of the same file, *generated* by `scripts/ci/decision-register.py --write` and never hand-edited; `.ai/state.md` and the audits point to an entry |
| Per-app setup | `<app>/README.md` | Category README one-liner only |
| Per-app config options | `<app>/CONFIG.md` (where it exists) | No duplication |
| Per-app upstream info | `<app>/UPSTREAM.md` | — |
| Which stacks run on real hosts, how critical each is, when each was last checked; the host component targets | `docs/in-use.md` | The Release Chain requires it before a tag; `host-baseline.md` owns the update policy for those components |
| AI entry point and rule precedence | `AGENTS.md` | `CLAUDE.md`, `.github/copilot-instructions.md`, `.cursor/rules/00-project.mdc` — pointers only, never a rule of their own |
| Working context for AI sessions | `.ai/` | Mirrors the owners above in condensed form; `.ai/domains/*.md` restate `docs/standards/` and lose to them on any disagreement |

**Category README structure rule**: tables list existing stacks; planned candidates are listed separately. A category README carries no per-stack status: the facts per stack are in `LIFECYCLE.md`, owned as [`standards/status-model.md`](standards/status-model.md) states.

**The root README is an entry point, not an inventory.** All five categories carry their own README with the stacks in that category; the root links to them and to `LIFECYCLE.md`, and does not reproduce either. A status claim in the root README would be a third copy of a fact the stack already owns and the generator already presents. Everything derived from these owners is regenerated, not retyped:

```bash
python3 scripts/ci/lifecycle-report.py --write
```

**Generated is a presentation mode, not a second owner.** `LIFECYCLE.md`, `docs/security-coverage.md` and the register at the top of `.ai/decisions.md` hold no fact of their own: every value is read from the canonical source named above, each is written only by its script — `scripts/ci/lifecycle-report.py --write`, `scripts/ci/security-coverage.py --write`, `scripts/ci/decision-register.py --write` — and none is edited by hand. A wrong value in one is corrected at that source and the file regenerated — editing the generated file changes nothing that survives the next run.

---

## Maintenance responsibility

Who keeps a file current. This is a role, not ownership of the facts inside the file: a file may carry facts owned elsewhere, and the role below keeps the file — its content, its references and its mirrors — correct.

| Document | Maintenance responsibility | When to touch |
|---|---|---|
| `README.md` | Maintainer | Any user-visible change |
| `ROADMAP.md` | Maintainer | Planning, milestones |
| `SECURITY.md` | Maintainer | Policy updates |
| `docs/standards/*` | Maintainer | Standard evolution |
| `docs/bugfixes/*` | Whoever fixed the bug | At the event |
| App `README.md` | App contributor | When changing that app |
| App `UPSTREAM.md` | App contributor | At version bumps |

---

## Stack criteria

Every stack is held to these ten points. Points 1–4 and part of 8–10 are
enforced by `check-baseline.py` and `check-structure.py` for every stack, so a
stack that misses one fails CI. Points 5–7 are what a run on a host checks; its
date and the version that ran go into `Last verified`. See
[`standards/status-model.md`](standards/status-model.md) for what a stack
shows.

**Technical**

1. Image tag pinned — no `latest`, no major-only tags (e.g. `8`, `v2`)
2. Healthcheck present and verified working
3. Security baseline met — `no-new-privileges`, network isolation, secrets via Docker Secrets or `_FILE` pattern
4. No hardcoded values — everything configurable via `.env`; every route ships closed (`access-vpn`) with a stated auth posture, and an environment secret ships empty and is required in compose (`public-default`, `auth-posture`, `placeholder-secret`)

**Tested**
5. Clean install on a fresh environment completed
6. Core function verified — the app is usable, not just "container running"
7. Traefik routing confirmed working (HTTPS, correct middleware)

**Documented**
8. `UPSTREAM.md` present — source, `Last verified: YYYY-MM-DD (vX.Y.Z)`, upgrade checklist
9. `UPSTREAM.md` includes license — name (e.g. MIT, Apache 2.0, AGPL-3.0) and a note if it deviates from standard self-hosting use (see [licence policy](sovereignty/provenance.md#what-this-blueprint-accepts))
10. `.env.example` complete — all required fields present, no real domains or credentials as defaults

> **Note on rising bar:** Apps tested in earlier versions of the blueprint may not
> meet all current criteria. When an app runs on a host again, it is brought up to
> the current standard before the new date is recorded.

---

## Chains

A chain is a defined sequence of files to check and update for a specific trigger. Each chain is independent — run only what the trigger requires. Chains can be combined or run partially.

---

### Session Chain

**Trigger**: work changes release information, plans, handoff context or produces
significant operational evidence.

Update the affected owner only: `CHANGELOG.md` for notable changes, `ROADMAP.md`
for changed plans, `.ai/state.md` for active context. A host or maintenance record
is useful for significant evidence or incidents. Routine sessions need no log row.

---

### App Chain

**Trigger**: new app added, existing app re-verified, or significantly changed.

| Step | File | Action |
|---|---|---|
| 1 | `<app>/docker-compose.yml` | Follows compose structure → `docs/standards/compose-structure.md` |
| 2 | `<app>/.env.example` | Follows env structure → `docs/standards/env-structure.md` |
| 3 | `<app>/docker-compose.yml` | Passes security baseline → `docs/standards/security-baseline.md` |
| 4 | `<app>/README.md` | Setup + verify steps accurate and tested |
| 5 | `<app>/UPSTREAM.md` | Image source, license, changelog link current; `Last verified: YYYY-MM-DD (vX.Y.Z)` updated |
| 6 | `<app>/.gitignore` | Covers `volumes/`, `.secrets/`, `.env` |
| 7 | Category README | The stack is listed in its category |
| 8 | Root `README.md` | Update the overview only if its scope, examples or navigation change; do not duplicate the category inventory |
| 9 | `CHANGELOG.md` | Change documented |

---

### Maintenance round

Pins move in one round a month, not release by release. Upstream projects publish
every week, some almost every day; following each one makes every week a release
week and buries the change that matters among the ones that do not.

- **Cut-off:** the first Monday of the month. A round takes the upstream releases
  published by then that are at least seven days old, the same wait as
  `minimumReleaseAge` in `renovate.json`. A release published later waits for the
  next round.
- **One branch, one pull request:** `maintenance/<YYYY-MM>`, one commit per stack so
  a regression points at its stack, and one commit with the data of the latest
  weekly image scan (Version Chain step 7). The round starts no scan of its own.
- **Lab runs** follow the criticality in [`in-use.md`](in-use.md#criticality); a
  stack outside it needs its release notes read.
- **Between rounds** `dev` takes fixes and documentation, grouped by topic. A new
  upstream release is noted for the round, not applied.

**Out of turn:** a pin moves at once, in a pull request of its own, when all three
hold: the stack is in [`in-use.md`](in-use.md); the flaw is CRITICAL or HIGH and
reachable in the configuration the stack ships; upstream has a release that fixes
it. A flaw in a feature the example leaves off waits for the round. The timelines
in [`SECURITY.md`](../SECURITY.md) hold for flaws in this repository itself.

A round, or an out-of-turn fix, that changed something an operator would take ends
in a patch tag (Release Chain). A month in which nothing relevant changed has no
tag. A minor version marks a milestone of [`ROADMAP.md`](../ROADMAP.md) instead.

---

### Version Chain

**Trigger**: the monthly maintenance round, or an out-of-turn security fix
([Maintenance round](#maintenance-round)). Steps 1 to 6 run per stack; step 7 runs
once, at the end of the round.

A check runs when its answer can have changed and someone needs it. A finding
changes with the vulnerability database, which the weekly image scan covers, and it
blocks nothing. A scan for each pin move or release costs about 30 minutes and
decides nothing.

| Step | File | Action |
|---|---|---|
| 1 | Release notes | Read changelog — any breaking changes, removed features, required migrations? |
| 2 | Security advisories | Check the upstream GitHub repo for open CVEs or security advisories against the current and new version (`Security` tab → `Advisories`) |
| 3 | `<app>/.env.example` | Move the pin after upstream review and relevant checks; state whether a clean install or upgrade was tested |
| 4 | `<app>/.env.local.example` | Bump the same pin, where the local stack runs the same image. `check-structure.py` fails on a local pin that lags production (`local-pin-drift`) |
| 5 | `<app>/UPSTREAM.md` | Update version reference, release notes and migration requirements; preserve `Last verified` unless a new host test establishes it |
| 6 | `<app>/docker-compose.yml` | Check if any compose changes are needed (new envs, removed features, healthcheck changes) |
| 7 | Upstream data | Once per round, after the last pin, and without a new scan: take `upstream-status.json` from the latest weekly run on `main` (`gh run list --workflow trivy.yml --event schedule --status success --limit 1`, then `gh run download <run> -n stack-status`) to the repository root. Run `python3 scripts/ci/lifecycle-report.py --write`, also after an out-of-turn fix; it updates `LIFECYCLE.md` and the generated findings block under `## Open findings` in each stack README. The weekly run reads the pins on `main`, so a pin or image moved since reads as not checked or not scanned yet. Its findings appear after the release, with the next weekly run, and reach the repository with the next round. A CRITICAL finding a pin carries in that data is fixed by the newest upstream release that removes it. Only where none exists does it go into `.trivy-baseline.json` as an exception for that image — the stacks that use it, why the pin cannot move, the risk — and the README gets the reason in a sentence below the generated block. `trivy-gate.py --prune` removes what the scan no longer finds |
| 8 | `docs/bugfixes/` | Record significant incidents, recovery steps or reusable lessons; routine corrections need no incident file |
| 9 | `CHANGELOG.md` | Version bump documented |

Step 4 exists because its absence was the whole defect: the chain named only
`.env.example`, so no bump ever reached the local file, and 41 pins across 39
stacks had drifted behind production — `apps/homepage` by ten minor versions —
without anyone deciding they should. A local stack whose version nobody ships is
not an evaluation of this repository.

---

### Standards Chain

**Trigger**: a standard in `docs/standards/` is updated or a new standard is added.

| Step | File | Action |
|---|---|---|
| 1 | `docs/standards/<changed-file>` | Update the standard itself |
| 2 | Every stack | Check compliance with the updated standard; fix the drift, or note it in the stack's README or `UPSTREAM.md` until the next run on a host |
| 3 | `CHANGELOG.md` | Standard change documented |
| 4 | `docs/maintenance-log.md` | which apps were checked, which have open drift |

---

### Consistency Chain

**Trigger**: before a release, or when the repo has grown significantly.

| Step | File | Action |
|---|---|---|
| 1 | All category READMEs | Every stack directory has a row; every planned entry is listed apart from the stacks |
| 2 | Root `README.md` | Overview and links agree with category listings; the root does not duplicate inventories |
| 3 | All `.env.example` | No real hostnames or vendor values as defaults — `example.com` or empty |
| 4 | All `docker-compose.yml` + scripts | Unresolved placeholders do not reach deployed configuration; documented template sentinels remain valid |
| 5 | `ROADMAP.md` | Direction items still reflect intent; shipped items removed from Direction |
| 6 | `docs/architecture.md` | Still accurate — new category? changed networking? |
| 7 | `CHANGELOG.md` + `ROADMAP.md` | Version comparison links correct |

---

### Release Chain

**Trigger**: a maintenance round or an out-of-turn security fix has merged into
`dev` and changed something an operator would take (patch, `vX.Y.Z`), or a
milestone of `ROADMAP.md` has been reached (minor, `vX.Y.0`). The maintainer sets
the tag.

Run the full Consistency Chain first, then:

| Step | File | Action |
|---|---|---|
| 1 | `CHANGELOG.md` | Move `[Unreleased]` to `[X.Y.Z]` heading; update comparison links |
| 2 | `ROADMAP.md` | Remove shipped items from the open lists; shipped work is in `CHANGELOG.md` |
| 3 | `README.md` | Bump version badge (`v0.X.Y-blue`) |
| 4 | `upstream-status.json` | Unchanged: the round committed the data of the latest weekly scan. A release starts no image scan |
| 5 | `LIFECYCLE.md` | Read the stacks whose pin moved since their last test: is any likely broken by a dependency update? |
| 6 | [`in-use.md`](in-use.md) | **Every stack in use checked as of the round's cut-off** — new version, security fix, breaking change, lab upgrade test — with the version checked and the date. A release published after the cut-off belongs to the next round, unless it is an out-of-turn security fix |
| 7 | Secret scan | Run CI by `workflow_dispatch` on `dev`: gitleaks scans the whole history. A finding is removed, or listed by fingerprint in `.gitleaksignore` with its reason, before the tag |
| 8 | GitHub | Every tag gets a Release page: `gh release create vX.Y.Z --draft` with the tag's `CHANGELOG.md` section as its text — review, then publish |
| 9 | `dev` | After the release pull request into `main` is merged, merge `main` back into `dev` through a pull request. `main` requires a pull request branch to be up to date with it, and without this the next release pull request from `dev` shows as out of date because of the previous release's merge commit |
| 10 | `v1.0.0` only | **Both surfaces ready?** The repository *and* the operator site have to meet the criteria in [`ROADMAP.md`](../ROADMAP.md#v10--complete-and-hand-off-ready). The site being live does not count. If the site is unfinished, the tag waits — there is no partial 1.0. |

---

## Historical record

Dated maintenance history has its own files, so this document stays the reference
a maintainer needs while working rather than the archive of previous work:

| Record | Where |
|---|---|
| What each session established, in sequence | [`maintenance-log.md`](maintenance-log.md) |
| The 2026-07-26 repo-wide pin inventory | [`audits/dependency-sweep-2026-07-26.md`](audits/dependency-sweep-2026-07-26.md) |
| One incident — symptom, cause, fix | [`bugfixes/`](bugfixes/) |
| A dated inspection of a state | [`audits/`](audits/) |
