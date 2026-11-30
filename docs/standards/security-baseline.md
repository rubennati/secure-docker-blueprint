# Security Baseline

## Required for Every Service

```yaml
security_opt:
  - no-new-privileges:true
```

Prevents privilege escalation inside the container. Required on every service.
Exceptions must be documented in `scripts/ci/check-baseline.py` with a full
justification (reason, alternatives considered, risk acceptance) — see
[`docs/standards/ci.md`](ci.md).

## Recommended

### Read-only Root Filesystem

```yaml
read_only: true
tmpfs:
  - /tmp
  - /run
```

Use when the image supports it. Examples: Redis, Whoami, Socket Proxy.
Skip for images that write to the root filesystem (Ghost, Paperless).

### Capability Drop

```yaml
cap_drop:
  - ALL
cap_add:
  - NET_BIND_SERVICE    # Only if binding to port < 1024
```

Ideal for lightweight services (Whoami, dnsmasq).

**An image that drops privileges itself needs capabilities to do it.** The official
PostgreSQL and Redis entrypoints start as root, fix ownership on the data directory,
and then switch to the service user. `cap_drop: ALL` alone removes what that
sequence needs, and the container exits before the server starts — PostgreSQL on
`chown: Operation not permitted`, Redis on `setpriv: setresuid failed`. Both need:

```yaml
cap_add:
  - CHOWN
  - DAC_OVERRIDE
  - FOWNER
  - SETGID
  - SETUID
```

No checker catches this, because a missing capability is not visible in the compose
file — only in a container that never becomes healthy. Establish the set the same
way it was established here, against the image the stack pins:

```bash
docker run --rm --cap-drop ALL <image>     # read the first denial in the log
```

Add back what the log names, one capability at a time, and record the result beside
the `cap_add` block. A set copied from another stack is a guess.

#### Per image family

One question decides the set: **does the container start as root and drop to its
own user, or start as that user?** Started as root, the entrypoint needs the
capabilities to fix ownership and switch user. Started as its own user (`user:`),
it needs none, but the data directory has to belong to that user before the first
start, because nothing inside the container can change it any more.

| Family | Started as root: `cap_add` | Started as its own user | `read_only` | Established |
|---|---|---|---|---|
| `postgres` (official, Alpine and Debian) | `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETGID`, `SETUID` | not used here | works with tmpfs on `/tmp`, `/run`, `/var/run`; not applied yet | measured, [#40](https://github.com/rubennati/secure-docker-blueprint/issues/40) |
| `redis`, `valkey` (official) | the same five | `user: "999:1000"` on Alpine, `"999:999"` on Debian; no capability | yes, tmpfs on `/tmp` | measured, [#40](https://github.com/rubennati/secure-docker-blueprint/issues/40); IDs from the upstream Dockerfiles |
| `nginx` (official) | `CHOWN`, `SETGID`, `SETUID` | — | with tmpfs on the cache, run and tmp paths | measured, [#40](https://github.com/rubennati/secure-docker-blueprint/issues/40) |
| `nginxinc/nginx-unprivileged` | — | already; no capability | yes | measured, [#40](https://github.com/rubennati/secure-docker-blueprint/issues/40) |
| `mariadb` | `SETGID`, `SETUID`; `DAC_OVERRIDE` as well where the entrypoint reads the operator's mode-600 password files (`apps/nextcloud`) | — | not established | measured, [stack refresh](../labs/stack-refresh/2026-11-08-results.md#capabilities): the image's own volume and `apps/nextcloud`'s named volume, first start and `down`/`up`; a bind-mounted data directory owned by another user is not covered |
| `mysql` (official) | `DAC_OVERRIDE`, `SETGID`, `SETUID` | — | not established | measured, [stack refresh](../labs/stack-refresh/2026-11-08-results.md#capabilities): the image's own volume and `business/invoiceninja`, first start and `down`/`up` |
| `mongo` (official) | `CHOWN`, `DAC_READ_SEARCH`, `SETGID`, `SETUID` with a bind-mounted data directory — `CHOWN` takes it over on the first start, `DAC_READ_SEARCH` lets the entrypoint search it on every later one; `SETGID`, `SETUID` alone in the image's own volume | — | not established | measured, [stack refresh](../labs/stack-refresh/2026-11-08-results.md#capabilities): `apps/unifi`, `business/opensign`, first start and two `down`/`up` |
| `memcached` (official) | none — the image starts as its own user | already | not established | measured, [stack refresh](../labs/stack-refresh/2026-11-08-results.md#capabilities): `business/openproject`, `business/zammad` |
| linuxserver.io and other s6-overlay images | not established | never `user:`, see below | — | — |

A Redis that reads its password from a secret through `sh` before handing over to
the entrypoint starts as root, so it takes the root column: the secret file belongs
to the host user, and only root with `DAC_OVERRIDE` reads it. `apps/nextcloud` and
`business/invoiceninja` are built that way.

An image outside this table is not covered by it, even when it is built on one of
these: `ghcr.io/immich-app/postgres` is a PostgreSQL image with its own build and
needs its own measurement.

**Seven capabilities need no exception.** `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETGID`
and `SETUID` are the set above — an entrypoint taking ownership of its data
directory and then dropping to its own user. `DAC_READ_SEARCH` belongs to it too and
is narrower than `DAC_OVERRIDE`: it reads and lists files root does not own, and
writes nothing (the official mongo entrypoint searches its mode-700 data directory
with it). They reach no further than the container's own filesystem and namespaces. `NET_BIND_SERVICE` is there for a
different reason: it permits binding a port below 1024 and nothing else, which is
narrower than running the process as root to achieve the same thing.

**Anything else is a decision, and `check-baseline.py` asks for it in writing.** A
capability outside those seven warns until the service has an entry in
`CAP_ADD_EXCEPTIONS` carrying reason, alternatives and risk — the same three fields
every other exception table uses. `SYS_ADMIN`, `NET_ADMIN`, `SYS_PTRACE` and
`SYS_RAWIO` each hand out a class of access that the drop was there to remove, and
naming one is cheaper than discovering it later in a diff.

**`cap_add: ALL` is forbidden and has no exception path**, like `privileged: true`.
Written under a `cap_drop: ALL` it reads as hardened and is not.

### Host devices

```yaml
devices:
  - /dev/sda:/dev/sda
```

A host device in a container is raw access to hardware — for a block device, read
and write at the sector level, whatever the filesystem above it says. Every
`devices:` entry warns until the service has an entry in `DEVICE_EXCEPTIONS`.

Three things make such an entry defensible rather than routine:

- **Name each device.** `/dev/sda`, not a whole class of devices.
- **Map it read-only where the use allows it** — `/dev/kmsg:/dev/kmsg:r` rather
  than `/dev/kmsg:/dev/kmsg`.
- **Put it in an opt-in overlay**, not in the stack's own compose file, so a
  deployment that does not want it is not carrying it by default. See
  `docs/standards/compose-structure.md`.

Where the host is yours, check whether the software also ships as a host binary.
A collector reading disks needs no container capability and no device mapping when
it runs on the machine directly — `monitoring/scrutiny` documents both routes and
recommends that one.

### Non-root User

```yaml
user: "${USERMAP_UID}:${USERMAP_GID}"
```

Only set when the image supports it. Don't guess — check the image documentation.

**⚠ Never use `user:` with s6-overlay or supervisord images.** These init
systems must start as root to set up `/run`, fix permissions, and then drop
privileges internally. Images like Paperless-ngx and Linuxserver.io containers
provide `USERMAP_UID`/`USERMAP_GID` or `PUID`/`PGID` environment variables
instead.

### Resource Limits

Every service carries a `memory`, a `pids` and a `memswap_limit`. An unbounded leak
runs until the kernel OOM-killer fires, and the process it selects is not necessarily
the one that allocated. A fork bomb exhausts the global pid space, after which the host
starts no further process, including a login shell.

A memory limit alone leaves swap unbounded. Docker grants a container as much swap
again as its memory limit when `memswap_limit` is unset, so a service inside its cap
can still page the host into unusability without ever being killed. The control is
that the allowance is **stated** rather than inherited; whether it is zero or a
deliberate amount is a per-workload value.

A CPU limit bounds neither. Under contention the scheduler distributes cycles, so a
container spinning on the CPU makes the others slow rather than unavailable. `cpus`
is therefore not part of this baseline; `compose-structure.md` states when one is
set.

The values, their derivation and the role table are in
[`compose-structure.md`](compose-structure.md#block-rules), which owns every rule in
this repository that carries a number — including which swap value belongs to which
workload.

## Secrets

### Rule

Use file-based Docker Secrets for passwords, tokens and API keys: `_FILE`
variables where supported, otherwise a custom entrypoint reading `/run/secrets/`.
Do not put secret values directly in Compose `environment:`. Existing deviations
use Pattern 3 and must be documented in the stack's `UPSTREAM.md` with the reason
and the limitation. File-based delivery remains the target for those stacks.

### Pattern 1: Image supports `_FILE`

```yaml
environment:
  POSTGRES_PASSWORD_FILE: /run/secrets/DB_PWD
secrets:
  - DB_PWD

secrets:
  DB_PWD:
    file: ./.secrets/db_pwd.txt
```

Supported by: PostgreSQL, MySQL/MariaDB, Paperless-ngx, Vaultwarden.
Not supported by: OnlyOffice, Seafile, Dockhand (use Pattern 2).

Vaultwarden supports `_FILE` but is not on Pattern 1 today: its password sits
inside `DATABASE_URL`, so the secret has to carry the whole connection string
(`DATABASE_URL_FILE`) or an entrypoint has to assemble it. Support for `_FILE` is
therefore not the same question as whether a stack is already on Pattern 1 — check
the stack's `UPSTREAM.md` for what actually blocks it.

### Pattern 2: Custom entrypoint

When the image doesn't support `_FILE` (Dockhand, Hawser, Vikunja), or when it
does but the value is a connection string the secret would have to carry whole
(Vaultwarden):

```sh
#!/bin/sh
set -e
# POSIX quirk: `export VAR=$(cmd)` masks cmd's exit status — export is a special
# builtin whose own exit code (always 0) is what set -e sees. A failing cat is
# silently ignored and VAR is set to empty. Use intermediate variables instead:
_pwd="$(cat /run/secrets/db_pwd)"   # set -e fires here if cat fails
export DATABASE_PASSWORD="$_pwd"
unset _pwd
exec "$@"
```

**Wrong — set -e does NOT catch a failing cat here:**

```sh
export DATABASE_PASSWORD="$(cat /run/secrets/db_pwd)"  # silent failure!
```

```yaml
entrypoint: ["/bin/sh", "/config/entrypoint.sh"]
volumes:
  - ./config/entrypoint.sh:/config/entrypoint.sh:ro
```

### Pattern 3: Documented environment exception

Some stacks still pass a secret through Compose environment interpolation, for
example credentials embedded in a JSON object or connection string where no
file-based delivery or assembly wrapper is implemented. Keep the value in the
stack's gitignored `.env`, never in `.env.example` or a committed Compose file,
and record the reason in `UPSTREAM.md`. `.env.example` ships the variable empty,
and the compose file requires it with `${VAR:?Set VAR in .env}`, so a forgotten
value stops `docker compose` instead of starting the application with a
placeholder; `__REPLACE_ME__` fails `check-structure.py` (`placeholder-secret`). Gitignore prevents accidental commits;
it does not hide the resolved value from Docker container inspection. This is an
accepted limitation, not the same isolation as Patterns 1 and 2.

## Docker Socket

### Never mount directly on the app container

```yaml
# WRONG
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

### Always use a Socket Proxy

```yaml
# CORRECT
socket-proxy:
  image: tecnativa/docker-socket-proxy:3.4@sha256:027f9fa5ee70be5836eeaa10ce889d7a83f34a8db16a7f412818b92997e0beab
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock:ro
  environment:
    CONTAINERS: "1"    # Only what the app needs
    POST: "0"          # Write access only when required

app:
  environment:
    DOCKER_HOST: tcp://socket-proxy:2375
```

Exception: Hawser — needs direct socket access as its core function. Socket proxy is the target pattern but requires upstream TCP support (tracked in Hawser issue tracker). Until then, the direct mount is an accepted, documented deviation.

## Network Isolation

- Databases, Redis, internal services: **only** in `app-internal` network
- Web apps: their proxy network (default the stack's own `<project>-edge`, or the shared `proxy-public`) + `app-internal`
- Database ports **never** exposed on host
- A security control plane belongs on a dedicated core-to-core network, not on
  `proxy-public`. `core/crowdsec` is on `crowdsec-security` alone, so its LAPI,
  AppSec and metrics ports answer Traefik and no application container.

That last rule is control-plane segmentation and defense in depth, not the closing
of a known exploit. The LAPI authenticates every action that changes state — a
bouncer key reads decisions and can neither create nor delete one — and the AppSec
endpoint answers 401 without a valid remediation key. What closed membership removes
is the unauthenticated surface on port 6060 and the reach a compromised application
container would otherwise have to the control plane policing it. The network model
itself is owned by [`networking.md`](networking.md).

## Checklist

- [ ] `no-new-privileges:true` on every service
- [ ] `read_only: true` where possible
- [ ] Secrets via `secrets:` block; any environment exception follows Pattern 3 and is documented
- [ ] Secret files generated without trailing newlines (`| tr -d '\n'`)
- [ ] Docker socket only through socket proxy
- [ ] Config mounts with `:ro`
- [ ] Database only in internal network
- [ ] Images pinned (never `:latest`)
- [ ] `./.secrets/` and `./volumes/` in `.gitignore`
- [ ] `memory` and `pids` limit on every service (`deploy.resources.limits`) — values per [`compose-structure.md`](compose-structure.md#block-rules)
