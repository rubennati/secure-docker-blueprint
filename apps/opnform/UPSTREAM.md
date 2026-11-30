# Upstream Reference

## Source

- **OpnForm project:** https://opnform.com/
- **GitHub:** https://github.com/JhumanJ/OpnForm
- **Docker images:** `jhumanj/opnform-api` + `jhumanj/opnform-client` on ghcr.io and Docker Hub
- **License:** AGPL-3.0
- **Decision facts checked:** not yet
- **Origin:** France · Julien Nahum · EU
- **Domain:** Publishing, forms and scheduling
- **Role:** Form builder with shareable forms and submissions
- **Last verified:** 2026-11-08 (2.8.4) — over IPv4, a new installation with Postgres 16.15, Redis with cap_drop: the first account registered and logged in through the API, a second registration refused, `/api/healthcheck` 200, the refused client answered `403`, login again after `down`/`up`; a restore through `docker exec` (docs/labs/stack-refresh/2026-11-08-results.md)

## What we use

- Upstream `jhumanj/opnform-api` (Laravel)
- Upstream `jhumanj/opnform-client` (Nuxt)
- Official `postgres:16.16-alpine`
- Official `redis:8.12.0-alpine`
- Docker Secret for Postgres password + inline duplicate for Laravel
- Bind-mount `./volumes/postgres`, `./volumes/redis`, `./volumes/api-storage`

## What we built vs. upstream

The inbox directory was empty — no inbox compose to diff against. This is assembled from:

- OpnForm's upstream `docker-compose.yml` in their GitHub repo
- Blueprint defaults (Docker Secrets, Traefik labels, `app-internal`, etc.)

Key design choices:

| Decision | Reason |
|---|---|
| **Path-based Traefik split on a single hostname** | OpnForm's UI and API share the same domain in upstream. Two Traefik routers on the same `Host(...)` rule with different `PathPrefix` matches + priority ordering |
| **API router priority 100 / UI priority 1** | API paths must match before the UI catch-all. Patterns: `/api`, `/open` (public form submission), `/storage` (uploads) |
| **`POST /forms/*` → API** | Public form submission posts go to the API, but the UI serves `GET /forms/*` for form-filling pages. Method-qualified rule separates them |
| **`POSTGRES_PASSWORD_FILE` used** | Postgres supports `_FILE` natively |
| **`DB_PASSWORD` inline** (as `DB_PWD_INLINE`) | Laravel config reads from env only. Same pattern as Monica, BookStack, Immich |
| **Redis read-only + tmpfs on /tmp** | Hardening consistent with Paperless-ngx, Lychee |
| **`SELF_HOSTED=true`** | Hides billing / cloud-only UI elements |
| **`REGISTRATION_DISABLED=true`** default | Avoids stranger signup on the public form endpoint |
| **Mail driver defaults to `log`** | Safe default — user sets SMTP explicitly |
| **`app-internal` network (`internal: true`)** | Isolate Postgres + Redis |
| **`security_opt: no-new-privileges`** on all services | Baseline |
| **`access-vpn`, `limit-standard` and `headers-standard` as shipped** | The first sign-up becomes the admin; open the route (`access-public`) after that, as forms are meant to be filled by external users |

## Version notes

- Moved from `2.8.4` to `2.8.6` on 2026-11-23 (released 2026-11-19). 2.8.6 is
  upstream's security release for the API image: PHP `8.3.36` → `8.3.37`, the
  PHP security release of 2026-11-19 (among them the critical
  CVE-2026-129289, PHP-FPM request smuggling through an unread request body,
  which applies to this stack's php-fpm behind nginx, and the session and
  timezone-cache use-after-free advisories CVE-2026-126714, CVE-2026-115560,
  CVE-2026-129481 and CVE-2026-129496), on Alpine 3.24.4, which also removes
  `brotli-libs` 1.2.0 (CVE-2026-111497). The bundled-compose nginx `1.30.7`
  does not apply here; this stack runs its own `nginx:1.31.10`. No OpnForm GHSA
  is published. 2.8.6 also returns less personal data through MCP. 2.8.5 adds
  the nullable `failure_streak` column to `form_integrations`; the API
  entrypoint runs the migration at start, and integrations now pause after
  repeated delivery failures. 2.8.5 makes `TRUSTED_PROXIES`, when absent,
  trust `X-Forwarded-Proto` from any address and nothing else. The variable
  this stack set, `APP_TRUSTED_PROXIES: "*"`, is read by no OpnForm code, so it
  is removed from both compose files; the stack now runs on that fallback,
  which gives HTTPS detection behind Traefik (see the README's Security Model).
  2.8.5 adds `OPNFORM_TELEMETRY_DISABLED` as the new name of the telemetry
  switch; `OPNFORM_ANONYMOUS_TELEMETRY_DISABLED`, set here, is still read while
  the new one is absent. Upgraded on data from 2.8.4: the migration ran, the
  admin logged in, the form and its submission were kept, a second
  registration was refused. Sources:
  https://github.com/OpnForm/OpnForm/releases/tag/v2.8.5,
  https://github.com/OpnForm/OpnForm/releases/tag/v2.8.6,
  https://github.com/OpnForm/OpnForm/pull/1418,
  https://docs.opnform.com/deployment/docker#if-a-reverse-proxy-is-in-front-of-opnform,
  https://github.com/php/php-src/security-advisories

- Moved to `2.8.4` on 2026-11-05 (released 2026-11-05). Both images now carry the tag. No database migration from 2.8.1
  to 2.8.4; API and client move together, as `APP_TAG` names both. 2.8.2
  saves edits to existing integrations correctly and filters shared and
  transition address ranges in webhook URLs more strictly; 2.8.3 also rejects
  Teredo IPv6 addresses in webhook and PDF image URLs; 2.8.4 updates six
  Symfony components to 7.4.23 for their security fixes. 2.8.4 adds the
  hostname to the instance telemetry; this stack keeps
  `OPNFORM_ANONYMOUS_TELEMETRY_DISABLED=true`, so none is sent. No compose
  change. CRITICAL findings 1 -> 1: the API image still ships Alpine
  `brotli-libs` 1.2.0 (CVE-2026-111497, fixed in 1.2.1); the client image has
  none. Sources: https://github.com/JhumanJ/OpnForm/releases/tag/v2.8.2,
  https://github.com/JhumanJ/OpnForm/releases/tag/v2.8.3,
  https://github.com/JhumanJ/OpnForm/releases/tag/v2.8.4
- Moved to `2.8.1` on 2026-11-05. Not 2.8.3:
  `jhumanj/opnform-api` carries 2.8.2 and 2.8.3, but `jhumanj/opnform-client`
  stops at 2.8.1 on Docker Hub — the release pipeline runs for both tags were
  cancelled — and `APP_TAG` names both images. Move to 2.8.3 once the client
  tag exists (2.8.2 and 2.8.3 tighten webhook and PDF image URL filtering and
  add no migration). In the range: 2.6.0 and 2.7.0 carry database migrations,
  which the API image runs at start — back up first. 2.7.0 stops sending
  answers to an embedding page by default, revokes sessions and tokens on a
  password change, requires public HTTPS endpoints without redirects for OIDC,
  a TXT proof for new custom domains, and `X-AI-Completion-Token` when polling
  an AI completion. 2.6.1 routes `/api/_nuxt_icon/` to the client in nginx;
  `docker/nginx.conf` already carries it. 2.8.1 adds the optional
  `PUBLIC_UPLOADS_MAX_FILE_SIZE` (50 MB default for temporary uploads), 2.6.0
  the optional `EMAIL_TRACKING_SNS_TOPICS`. Security: 2.6.1 rebuilds on PHP
  8.3.36 for CVE-2026-109618 and CVE-2026-109619 and disables PHP session upload
  progress; 2.7.0 hardens password resets, credential revocation, OAuth/OIDC,
  domain ownership and file signing. No GHSA is published.
- nginx `1.31.10` (2026-11-23) fixes CVE-2026-132779, excessive CPU use with
  `ssl_early_data`. This nginx terminates no TLS, so it does not reach this stack; the pin
  moves to the newest release. Source: https://nginx.org/en/security_advisories.html
- nginx `1.31.9` (2026-11-18) is a security release: CVE-2026-125283 (buffer overflow with
  `try_files` and `alias` together), CVE-2026-123007 (HTTP/2 flow-control window overflow),
  CVE-2026-123633 and CVE-2026-121810 (use-after-free in HTTP/2 and HTTP/3 when
  `worker_connections` run out), CVE-2026-123634 (`resolver`), CVE-2026-113425 (mail proxy),
  CVE-2026-120967 and CVE-2026-120993 (stream module, PROXY protocol v2). Pinned to `1.31.10` since 2026-11-26 (below); this nginx sits behind
  Traefik and speaks HTTP/1.1. No
  configuration in this repository combines `alias` with `try_files`; `nginx -t` passes on
  the 1.31.9 image. Source: https://nginx.org/en/CHANGES
- nginx moved to `1.31` on 2026-11-05.
  1.29.7 enables upstream keepalive by default and makes `proxy_http_version`
  default to 1.1 without a `Connection` header; `docker/nginx.conf` sets both
  explicitly on its proxied locations. 1.31.0 rejects HTTP/2 and HTTP/3
  requests carrying connection-specific headers; this nginx listens on plain
  HTTP/1.1 behind Traefik. Security fixes in the range include CVE-2026-27654
  (1.29.7), CVE-2026-1642 (1.29.5), CVE-2026-42945, CVE-2026-42926,
  CVE-2026-40460 (1.31.0), CVE-2026-9256 (1.31.1), CVE-2026-42530 (1.31.2),
  CVE-2026-56434 (1.31.3), CVE-2026-90439 (1.31.6), CVE-2026-15176,
  CVE-2026-93479, CVE-2026-95101, CVE-2026-97629 and CVE-2026-97205 (1.31.7).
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
  unmaintained one. OpnForm's deployment guide names Redis without a version. The
  image's entrypoint now drops to the `redis` user only when SETUID and SETGID are
  in the capability bounding set, empties that set while dropping, and fixes
  ownership only of `*.rdb` files and `appendonlydir` in `/data`. This service
  starts as root with Docker's default capabilities, so it drops to UID 999 as
  before; no compose change. Sources:
  https://github.com/redis/redis/releases/tag/8.0.0,
  https://github.com/redis/redis/releases/tag/8.10.3,
  https://github.com/redis/docker-library-redis/blob/release/8.10/alpine/docker-entrypoint.sh,
  https://docs.opnform.com/deployment
- Moved `redis` to `8.12.0-alpine` on 2026-11-30 (released 2026-11-22), a new minor of
  the same major. The release notes list new commands, more compact encodings and bug
  fixes, and no breaking change. Redis does not load data files written by a newer
  version, so a rollback needs the backup of the Redis data. 8.12.0 read an 8.10.3 data
  directory unchanged: several key types, a TTL, RDB and AOF. Source:
  https://github.com/redis/redis/releases/tag/8.12.0

## Upgrade checklist

1. Check [OpnForm releases](https://github.com/JhumanJ/OpnForm/releases) — note schema migrations in the changelog
2. Back up:

   ```bash
   # DB dump
   docker compose exec -T db sh -c \
     'pg_dump --clean --if-exists -U "$POSTGRES_USER" "$POSTGRES_DB"' \
     > opnform-db-$(date +%Y%m%d).sql
   # API storage (uploaded files, form logos)
   tar czf opnform-storage-$(date +%Y%m%d).tgz volumes/api-storage/
   ```

3. Bump `APP_TAG` in `.env` (use the same tag for both `api` and `client`)
4. `docker compose pull && docker compose up -d`
5. Watch Laravel migration output:

   ```bash
   docker compose logs api --follow
   ```

6. Verify: log in, open an existing form, submit a test response, check the response lands in Postgres

### Rollback

Restore DB dump and `volumes/api-storage/`, revert `APP_TAG`.

## Useful commands

```bash
# Shell into the API
docker compose exec api bash

# Laravel artisan
docker compose exec api php artisan <command>

# Run pending migrations manually
docker compose exec api php artisan migrate --force

# Rotate APP_KEY (invalidates sessions + encrypted response data)
docker compose exec api php artisan key:generate --show

# Manual DB backup
docker compose exec -T db sh -c \
  'pg_dump --clean --if-exists -U "$POSTGRES_USER" "$POSTGRES_DB"' > dump.sql

# Restore DB
cat dump.sql | docker compose exec -T db sh -c \
  'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

## Integration patterns

### OpnForm → n8n / NocoDB

OpnForm supports outgoing webhooks per form:

1. Form settings → **Integrations → Webhook**
2. Target URL: `https://<n8n-host>/webhook/<path>` (or NocoDB's webhook URL — though usually n8n sits in between for transformation)
3. Payload contains the submission as JSON plus the form metadata

This pattern gives you: external user fills OpnForm → webhook fires → n8n normalises / enriches → NocoDB inserts the row. All on your infrastructure, no cloud.

### OpnForm → SMTP

To send confirmation emails to respondents, set:

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp-relay.brevo.com   # or your own
MAIL_PORT=587
MAIL_USERNAME=<username>
MAIL_PASSWORD=<api key>
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=forms@example.com
```

Brevo (ex-Sendinblue) free tier covers typical self-hosted form volume.
