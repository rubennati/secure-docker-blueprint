# Upstream Reference

## Source

- **Project site:** https://cal.diy/
- **Upstream (ultimate):** https://github.com/calcom/cal.diy — the community edition our fork's `main` mirrors 1:1
- **Fork (image source):** https://github.com/rubennati/cal.diy — **cal.forte**, a security-first, review-gated fork
- **Image registry:** `ghcr.io/rubennati/cal.diy`
- **Docs:** https://cal.diy/docs
- **License:** MIT
- **Decision facts checked:** not yet
- **Relationship:** Community-edition spin-out of Cal.com (2026, after Cal.com moved its production code behind a closed-source licence). This blueprint consumes the **hardened fork**, not upstream directly.
- **Origin:** Fork · rubennati · upstream: US · Cal.com Inc · non-EU
- **Domain:** Publishing, forms and scheduling
- **Role:** Appointment booking pages, the community edition of Cal.com
- **Last verified:** 2026-11-08 (v6.2.0-6) — over IPv4: VAPID keys generated as `.env.example` describes, the first owner created through the setup API, a second setup answered `No setup needed.` before and after `down`/`up`, the refused client answered `403` (docs/labs/stack-refresh/2026-11-08-results.md)

## Why a fork?

Two reasons — and the second reshaped the fork in 2026:

1. **Reliable images.** Upstream (`calcom/cal.diy`) does not publish a dependable pre-built
   Docker image. The fork builds versioned images and pushes them to `ghcr.io/rubennati/cal.diy`.
2. **Security control.** After a compromise on a live instance (the SMTP credential was
   exfiltrated), the fork was restructured as **cal.forte** — a security-first, **review-gated**
   fork. Every upstream change is reviewed before it can reach a deployable image, so the
   blueprint no longer rides on the upstream community's security cadence.

Governance lives in the fork — read these before cutting a release: `FORK_PROCESS.md` (branch
contract + allowed divergence), `UPSTREAM_SYNC.md` (security-first sync rules), `SECURITY_REVIEW.md`
(the review gate), `IMAGE_BUILD.md`, `RELEASE_PROCESS.md`.

Branch model of the fork:

| Branch | Purpose |
|--------|---------|
| `main` | Untouched 1:1 mirror of `calcom/cal.diy` — **not deployable** |
| `develop` | Integration & review branch — upstream changes land and are reviewed here; **not deployable** |
| `release` | Reviewed source for image publication — every `v*` tag here triggers a Docker image build |

Consume **only** a reviewed tag or digest from `release` — never `latest`.

## What we use

- `ghcr.io/rubennati/cal.diy:v6.2.0-9` — built from the `rubennati/cal.diy` (cal.forte) fork's `release` branch
- `postgres:18.7` as primary backend
- `redis:8.12.0-alpine` for session cache and job queue (required by upstream)
- Custom entrypoint (`config/entrypoint.sh`) injects all secrets from Docker Secret files
  at runtime — Cal.diy has no native `_FILE` support for any of its secrets

## What we changed vs. upstream examples

| Change | Reason |
|--------|--------|
| Custom entrypoint for secret injection | Cal.diy has no `_FILE` support; entrypoint reads `/run/secrets/` files at runtime — no secrets in `.env` |
| `app-internal` network (`internal: true`) | DB and Redis not reachable from host |
| `no-new-privileges:true` on all services | Baseline |
| `read_only: true` + `cap_drop: ALL` + `tmpfs` + `pids_limit: 50` on Redis | Redis writes only to mounted `/data` volume; ephemeral paths served from tmpfs |
| `cap_drop: ALL` + `pids_limit` on all services | Limits Linux capabilities and process count on app (200), db (100), redis (50) |
| `VAPID_PRIVATE_KEY` as Docker Secret | Private key injected from `/run/secrets/` via entrypoint; not visible in `docker inspect` |
| Healthcheck-gated `depends_on` | Prevents app startup before Postgres is ready |
| `DATABASE_HOST: db:5432` | Required by `start.sh` for wait-for-it gate before Prisma migrations |
| `ALLOWED_HOSTNAMES` set to deployment hostname | Prevents host header injection |
| `CRON_API_KEY` randomised | Upstream default is a public string — protects `/api/cron/*` endpoints |
| Telemetry code removed from the fork | The upstream telemetry module is deleted and its absence is guard-enforced at build time. `CALCOM_TELEMETRY_DISABLED` was set here as well and has been removed: the variable switches off code that is not in the image, so carrying it suggested a control that was doing nothing |
| `NEXTAUTH_URL` set to `https://${host}/api/auth` | Without `/api/auth` path the container gets `CLIENT_FETCH_ERROR` |
| VAPID keys in `.env.example` | Required env vars — without them Cal.diy logs an error on every boot |
| Branding vars exposed | `NEXT_PUBLIC_APP_NAME`, `NEXT_PUBLIC_COMPANY_NAME`, `NEXT_PUBLIC_SUPPORT_MAIL_ADDRESS` |
| Logger level set to 3 | Info+ is appropriate for production; default is unset (verbose) |

## Why Cal.diy exists and why we ship it

Cal.com, Inc. announced in 2026 that they split their codebase:

- **Closed-source production core** — rewritten authentication, data handling, commercial billing. Stays with Cal.com, Inc. under a proprietary licence.
- **Cal.diy** — a stripped community edition under MIT, community-maintained, explicitly labelled "strictly for personal, non-production use." No security guarantees from Cal.com, Inc.

For a self-hosting blueprint that explicitly targets OSS-first deployments, Cal.diy is the honest option for users who want a fully OSS path and accept the "non-production" framing.

## Version notes

- Moved from fork release `v6.2.0-6` to `v6.2.0-9` on 2026-11-23 (released
  2026-11-12), pulled by digest as before: amd64 `sha256:bd6c53d8…`, arm64
  `v6.2.0-9-arm` `sha256:d446cd81…`; `v6.2.0-6` becomes the rollback pin. There
  is no `v6.2.0-7` image; a `v6.2.0-8` tag exists from an interrupted
  publication run, without arm64 image, release record or provenance, and must
  not be deployed. The release fixes the guest-email blocklist bypass
  (`BLACKLISTED_GUEST_EMAILS` entries after whitespace, in another case or with
  a `+tag` did not match) and replacement-pattern injection in custom event
  names (`$&`, `` $` ``, `$'`, `$$` in attendee names, host names or booking
  answers rewrote the title); both reach a public booking page. It takes the
  dependency fixes of Next.js 16.4.3, `@sentry/nextjs` 10.75.2, `handlebars`
  4.7.10, `next-auth` 4.24.15, `proxy-addr` 2.0.8, `shell-quote` 1.11.0,
  `trigger.dev` 4.5.9 and patched `axios`, `follow-redirects`, `protobufjs`,
  `node-forge`, `form-data`, `hono`, `multer`, `vite`, `js-yaml`,
  `systeminformation` and `tar`, and moves the runtime from Node.js 20 (no
  security fixes since 2026-04-30) to Node.js 22. No fork GHSA is published.
  The fork states that HIGH findings on unpinned transitive packages stay
  open, PBAC is still a deny-only placeholder and Teams stay inactive.
  Breaking for operators: `BLACKLISTED_GUEST_EMAILS` now matches as written, so
  entries that never took effect start blocking — this stack does not set it;
  tooling that execs into the container runs on Node.js 22. No schema,
  configuration or compose change. Upgraded on data from `v6.2.0-6` (local
  file, arm64 images): Prisma found its 595 migrations with none pending, the
  owner created by the setup API logged in, the event type and its public
  booking page (`200`) were kept, a second setup answered `No setup needed.`;
  the start logged `Error adding google credentials to DB`, which concerns the
  unset Google integration. The amd64 image was not run here. Sources:
  https://github.com/rubennati/cal.diy/releases/tag/v6.2.0-9

- Moved `postgres` from `17.11` to `18.6` on 2026-11-05. PostgreSQL 18 support: the README requires PostgreSQL 13 or newer
  (https://github.com/calcom/cal.diy); upstream's compose uses the untagged
  `postgres` image, 18 today. The 18 image keeps its cluster under
  `/var/lib/postgresql/18/docker`; `PGDATA: /var/lib/postgresql/data` in both
  compose files keeps it on the existing mount. A new major does not read the
  old cluster, so existing data moves by dump and restore: before the tag
  changes, `docker compose exec db sh -c 'pg_dumpall -U "$POSTGRES_USER"' >
  dump.sql`; `docker compose down`; move `./volumes/postgres` aside; set the new
  tag; `docker compose up -d db`; `docker compose exec -T db sh -c 'psql -U
  "$POSTGRES_USER" -d postgres' < dump.sql` (errors that the bootstrap role and
  database already exist are expected); then `docker compose up -d`. A return to
  the old major is only a restore of that dump.
- Moved `redis` from `7.4-alpine` to `8.10.3-alpine` on 2026-11-05, a new major
  ; the tag follows the 8.10 patch releases (8.10.3,
  2026-10-26). Redis 8 is offered under RSALv2, SSPLv1 or AGPLv3 at the user's
  choice (7.4: RSALv2 or SSPLv1). The image bundles the Query Engine, JSON, time
  series and probabilistic data types as modules, which the image's entrypoint loads
  at start on amd64 and arm64; this stack uses none of them. 8.x reads the 7.4 data
  files in place, but Redis does not load files written by a newer version, so a
  rollback needs the backup of the Redis data. The one potentially breaking change
  upstream lists: `GETRANGE` with an out-of-range negative end returns an empty
  string. Security fixes in the 8.10 line: CVE-2026-62356 (8.10.1, heap write when
  loading a Count-min sketch from an RDB file), queued `MULTI` commands keeping
  access to keys whose ACL permission was revoked (8.10.2), and a cluster-bus
  overflow that needs cluster mode (8.10.3). The 7.4 line still receives fixes
  (7.4.12, 2026-10-26); the move is to the newest stable line, not away from an
  unmaintained one. Cal.diy's own compose runs `redis:latest` and states no Redis
  version. The image's entrypoint now also empties the capability bounding set when
  it drops from root to the `redis` user, which needs `SETPCAP`: with this service's
  `cap_drop: ALL` and the five re-added capabilities alone, it would stop with
  `setpriv: apply bounding set: Operation not permitted`. `SETPCAP` is added to the
  Redis service's `cap_add` in both compose files; after the drop Redis holds no
  capability. Read from the entrypoint, not run. Sources:
  https://github.com/redis/redis/releases/tag/8.0.0,
  https://github.com/redis/redis/releases/tag/8.10.3,
  https://github.com/redis/docker-library-redis/blob/release/8.10/alpine/docker-entrypoint.sh,
  https://github.com/calcom/cal.diy/blob/main/docker-compose.yml
- Moved `redis` to `8.12.0-alpine` on 2026-11-30 (released 2026-11-22), a new minor of
  the same major. The release notes list new commands, more compact encodings and bug
  fixes, and no breaking change. Redis does not load data files written by a newer
  version, so a rollback needs the backup of the Redis data. 8.12.0 read an 8.10.3 data
  directory unchanged: several key types, a TTL, RDB and AOF. Source:
  https://github.com/redis/redis/releases/tag/8.12.0

## Upgrade checklist

When upstream releases a new version, follow the fork's `UPSTREAM_SYNC.md` + `SECURITY_REVIEW.md`:

1. Watch [Cal.diy GitHub releases](https://github.com/calcom/cal.diy/releases)
2. In the `rubennati/cal.diy` (cal.forte) fork:
   - **Sync `main`** from upstream (1:1 mirror, no edits)
   - `git checkout develop && git merge main` → **review the diff per `SECURITY_REVIEW.md`**, adjust CI/`.github` as needed
   - Promote `develop → release` only once the review gate passes
   - `git checkout release && git pull && git tag v6.2.0-5 && git push origin v6.2.0-5` → image built automatically
   - Fork release tags carry a `-N` suffix (`v6.2.0-4`, `v6.2.0-5`, …) so a fork rebuild is distinct from the upstream base version
3. Back up before upgrading:

   ```bash
   docker compose exec db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' \
     > caldiy-$(date +%Y%m%d).sql
   ```

4. Bump `APP_TAG` in `.env` to the new reviewed tag (or pin the digest — see `.env.example`)
5. `docker compose pull && docker compose up -d`
6. Watch Prisma migrations on first boot:

   ```bash
   docker compose logs app --follow
   ```

### Rollback

Restore DB dump, revert `APP_TAG`. Prisma migrations are forward-only.

## Useful commands

```bash
# Shell into app
docker compose exec app sh

# Manual DB dump
docker compose exec db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > dump.sql

# Restore DB
cat dump.sql | docker compose exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'

# Check app logs
docker compose logs app --follow --tail 50
```

## Fork release v6.2.0-6

Source commit `9b9df424e3f3ad94fd4a5fc4c5387764f1dbce65`, tree
`8db16d911d822c19331aaabb406eb846cacec673`. Published, not a prerelease. Pull the
digest and restart — no schema, no configuration and no API migration.

Containment and security work in the release:

- Zoho credential-host validation
- authenticated, signed Intercom configure handling
- owner-scoped public slot lookup
- PBAC placeholders changed from fail-open to fail-closed
- restored API-key tRPC adapter
- MIT LICENSE included in the runtime image
- patched Vitest
- stronger enforced release gates

**What the release does not fix.** It narrows exposure; it does not make the fork
hardened, and the pin should not be read as that claim:

- PBAC is not implemented
- Teams remain unsupported and not fully secured
- fork issue #14 is containment rather than full remediation
- two CRITICAL fixable library findings stay report-only — stdlib `CVE-2025-68121`
  and tar `CVE-2026-59873`
- fork issue #46 is an accepted P3 runtime-validation defect

None of it is exercised on a host from this repository: **Last verified** above still
reads `2026-07-26 (v6.2.0-3)`.

## Known limitations

- **No `_FILE` support** — mitigated via custom entrypoint; all secrets stay in `.secrets/` and never touch `.env`
- **Feature set is reduced vs. Cal.com** — Teams, Organisations, advanced Insights, SSO/SAML, Workflows removed
- **Community-maintained security cadence** — no dedicated security team; watch [releases](https://github.com/calcom/cal.diy/releases) manually

## Known gotchas (v6.2.0)

### 1. Base64/special-character passwords break the `postgresql://` URL

Cal.diy builds the database URL in the entrypoint as `postgresql://user:password@host/db`.
If the password was generated with `openssl rand -base64 32`, it will contain `/`, `+`, and `=`
characters — all of which break `pg-connection-string`'s URL parser, causing `ECONNREFUSED` to
`localhost:5432` rather than the actual database host.

**Workaround (applied in this blueprint):**

1. Generate the DB password with hex instead of base64 to avoid special characters entirely:

   ```bash
   openssl rand -hex 32 > .secrets/db_pwd.txt
   ```

2. The custom `config/entrypoint.sh` additionally URL-encodes the password before building
   `DATABASE_URL`, so it is safe with any generator:

   ```sh
   _enc_pwd="$(printf '%s' "${_raw_pwd}" | sed 's/%/%25/g; s/+/%2B/g; s|/|%2F|g; s/=/%3D/g')"
   ```

**Upstream status:** reported to [rubennati/cal.diy](https://github.com/rubennati/cal.diy) — the
upstream image's entrypoint does not URL-encode the password.

### 2. `/api/health` returns HTTP 500

The `/api/health` endpoint throws `TypeError: controller[kState].transformAlgorithm is not a function`
due to a Node.js stream API incompatibility in the `v6.2.0` image. The endpoint always returns 500,
which fails the default curl-based healthcheck.

**Workaround (applied in this blueprint):**

The healthcheck uses wget with an HTTP status grep plus a TCP fallback:

```yaml
test: ["CMD-SHELL", "wget -qO/dev/null http://127.0.0.1:3000/api/health 2>&1 | grep -q '200\\|301\\|302' || nc -z 127.0.0.1 3000"]
```

This reports the container healthy as long as port 3000 accepts connections, which is the correct signal.

**Upstream status:** reported to [rubennati/cal.diy](https://github.com/rubennati/cal.diy).
