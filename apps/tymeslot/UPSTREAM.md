# Upstream Reference

## Source

- **Image:** https://hub.docker.com/r/luka1thb/tymeslot
- **GitHub:** https://github.com/tymeslot/tymeslot
- **Docs:** https://tymeslot.app/docs · `README-Docker.md` and `docs/ADMIN.md` in the repository
- **License:** AGPL-3.0
- **Decision facts checked:** not yet
- **Origin:** Estonia · Diletta Luna OÜ (Tallinn) · EU
- **Domain:** Publishing, forms and scheduling
- **Role:** Meeting scheduling with booking pages, calendar sync and video links
- **Pinning:** the `-slim` tag, digest-pinned
- **Last verified:** 2026-11-08 (1.41.0) — over IPv4: moved from 1.39.0, the migrations on the first start, `/` redirecting to the login page as the README's check expects, the same after `down`/`up`, the refused client answered `403`; no account registered — the registration form is a LiveView page this run did not drive (docs/labs/stack-refresh/2026-11-08-results.md)

What that date covers: a clean install, migrations, the healthcheck, Traefik
routing under `acc-tailscale` and `sec-3`, registration and the LiveView
dashboard from a VPN client, and a verification mail delivered over SMTP. A
booking from a guest's side has not been exercised.

## What we use

- The official `-slim` image: application only, no bundled PostgreSQL. The
  plain tag runs a PostgreSQL server inside the app container.
- `postgres:18.7-alpine` as the database, the shape of upstream's
  `docker-compose.with-postgres.yml`
- The image's own `start-docker.sh` as the command: it validates
  `SECRET_KEY_BASE`, waits for the database, runs the Ecto migrations and
  starts the release as the `app` user. Nothing of it is copied or patched.
- Configuration through the environment variables documented in upstream's
  `.env.example` and read by `config/runtime.exs`

## Architecture

```text
Tailscale client → Traefik (TLS, 443) → tymeslot-app :4000 (Bandit, LiveView over websocket)
                                              │
                                              ├─ db :5432          (tymeslot-internal)
                                              └─ SMTP relay :587  (or apps/mailpit while trying it out)
```

## What we changed and why

| Change | Reason |
|--------|--------|
| `-slim` image + separate `db` service | A database belongs on `app-internal`, not inside a container on `proxy-public`; upstream offers exactly this split |
| `config/entrypoint.sh` in front of `start-docker.sh` | No secret has a `_FILE` variant; the wrapper exports `SECRET_KEY_BASE`, `DATA_ENCRYPTION_KEY`, `POSTGRES_PASSWORD`, `SMTP_PASSWORD` from `/run/secrets/` |
| `DATA_ENCRYPTION_KEY` required, not optional | Set from the first boot; without it stored credentials are tied to `SECRET_KEY_BASE`, and adding it later needs upstream's re-encryption sweep |
| `cap_drop: ALL` + `CHOWN`, `DAC_OVERRIDE`, `SETGID`, `SETUID` | The start script runs as root to prepare `/app/data` and switch user; the set was established by removing one capability at a time (`FOWNER` is not needed) |
| `read_only: true`, tmpfs on `/tmp`, `/run`, `/app/tmp` | The release writes its boot-time `sys.config` copy to `/app/tmp`; everything else goes to `/app/data` |
| Bind mounts instead of named volumes | Blueprint convention. Upstream's warning against a host path concerns the bundled PostgreSQL's `initdb`, which the slim image does not run |
| `bash /dev/tcp` healthcheck | The image ships neither curl nor wget; `/healthcheck` verifies database and job queue |
| Social login off, `WEBHOOK_BASE_URL` unset | Attack surface; the host is not reachable from the public internet, so push channels cannot be registered. Since 1.26.0 the `ENABLE_*_AUTH` variables outrank the admin page, so single sign-on is switched on in the compose file, not at `/admin` |
| Traefik labels, `access-vpn`, `limit-standard`, `headers-standard` | Blueprint standard. A first load is about ten requests, far below the burst of 500; the access policy is the deployment decision the README describes |

## Version notes

- Moved to `1.52.0-slim` on 2026-11-30 (released the same day), index digest
  `sha256:f1ded0be4b7308f3d21a0675f82f0c26461393594966536839f37fce6275cbf4`. Erlang
  distribution is no longer reachable from outside the container: in a running 1.52.0
  container, its port and epmd's (4369) listen on localhost only. The image builds on a
  dated Debian base and writes an Erlang crash dump to `/app/data`. Upstream's own
  compose files now set `read_only` and drop capabilities, as this stack already did.
  There are no new migrations: the local stack had 367 before and after, and kept an
  existing user row. With this stack's `docker-compose.yml`, a new installation became
  healthy, and again after a restart, and the login page answered 200. No advisory.
- Moved to `1.51.0-slim` on 2026-11-27 (released the same day), index digest
  `sha256:5ecd760d0918681a4506a230ab2d1abc1aa2d80e686b424603c6ce53ad8f73c9`, read from
  the registry. 1.50.0 and 1.51.0 fix group bookings, refunds and disputes in
  meeting payments, and 1.51.0 adds embed options; `start-docker.sh` is unchanged,
  and the one `config/runtime.exs` change concerns where the Stripe key is stored.
  Eight migrations run at the first start; on data from 1.49.0 they ran through,
  the account was there afterwards, the login page and `/healthcheck` answered, and
  the same after `down`/`up`. No advisory.
- Moved to `1.49.0-slim` on 2026-11-26 (released 2026-11-24), index digest
  `sha256:8e2ab533b12348a31bdfdd2ba02ca4fb79ee387036363655b1988df0628bfe5d`, read from
  the registry. Releases 1.42.0 to 1.49.0
  (https://github.com/tymeslot/tymeslot/releases). One breaking change, for meeting
  payments only (off here): 1.43.0 needs `STRIPE_CONNECT_CLIENT_ID`, the redirect URI
  `https://<domain>/dashboard/payments/connect/callback` and the Connect webhook event
  `account.application.deauthorized`, and drops `MEETING_PAYMENTS_DEFAULT_COUNTRY`.
  1.44.0 adds `TRUSTED_PROXIES` (empty by default): the public addresses of a CDN or
  load balancer to skip when the client address is resolved — behind Cloudflare
  (`proxied` profile) it takes Cloudflare's ranges, otherwise it stays empty, since
  Traefik is the only hop; an invalid entry stops the container. 1.46.0 adds optional
  e-mail verification of bookings. 35 migrations run at the first start; on data from
  1.41.0 they ran through, the existing account was there afterwards and the login
  page answered. PostgreSQL 14 or newer, unchanged. No advisory.
- Moved to `1.41.0-slim` on 2026-11-08, the digest
  re-resolved. 1.40.0 fixes sign-out with a stale security token; no
  configuration change.
- Moved to `1.39.0` on 2026-11-05. New index digest
  `sha256:ad7cfda6fe84a5693fb2da0820fb47c54d9f9e52700223430efaa70bf6cac352`, read
  from the registry; confirm it with checklist step 4. Breaking changes upstream:
  1.16.0 moves Zoom meetings on reschedule and needs the `meeting:update:meeting`
  scope, or `ZOOM_UPDATE_SCOPE_ENABLED=false` (Zoom is not configured here). 1.26.0
  lets a set environment variable outrank the value saved on the admin page:
  `REGISTRATION_ENABLED` and the hard-coded `ENABLE_GOOGLE_AUTH`,
  `ENABLE_GITHUB_AUTH` and `ENABLE_OAUTH_AUTH` in the compose file now decide, and
  the toggles at `/admin` no longer override them. 1.27.0 refuses to start when
  `DATA_ENCRYPTION_KEY` is not Base64 or decodes to fewer than 32 bytes; the key the
  README generates (`openssl rand -base64 48`) passes. 1.29.0 retires the Cloudron
  URL package (not used here). `start-docker.sh`, compared per step 2: it now reads
  `/app/data/.env` from the data volume as a layer below the container environment
  (variables set in the compose file still win, and the database-selection keys are
  ignored there), no longer defaults `ENABLE_GOOGLE_AUTH`, `ENABLE_GITHUB_AUTH` and
  `ALLOW_PRIVATE_IPS_FOR_VIDEO`, accepts `DATA_ENCRYPTION_KEYS` after a key rotation,
  and migrates through `Tymeslot.Release.migrate()`; it still forwards the
  environment the wrapper exports. The image moves to Elixir 1.20.4 on OTP
  28.5.0.7, drops Node.js and adds `/app/dotenv-reader.sh`; the `app` user (uid 1000)
  and the paths are unchanged. Migrations run at boot. Security fixes, with no CVE or
  GHSA IDs in the notes: plain-text copies of encrypted secrets and of poll, RSVP and
  free/busy link tokens dropped (1.22.0, 1.27.0), a narrower Content-Security-Policy
  (1.22.0), rate limits that simultaneous requests could slip past and IPv6 clients
  limited per network (1.27.0), Telegram webhooks refused with an empty secret
  (1.18.0), and data encryption key rotation without losing secrets.
- Moved `postgres` from `17.11-alpine` to `18.6-alpine` on 2026-11-05. PostgreSQL 18 support: the README requires PostgreSQL
  14+, with no upper bound (https://github.com/Tymeslot/tymeslot); upstream's
  own compose uses 17. The 18 image keeps its cluster under
  `/var/lib/postgresql/18/docker`; `PGDATA: /var/lib/postgresql/data` in both
  compose files keeps it on the existing mount. A new major does not read the
  old cluster, so existing data moves by dump and restore: before the tag
  changes, `docker compose exec db sh -c 'pg_dumpall -U "$POSTGRES_USER"' >
  dump.sql`; `docker compose down`; move `./volumes/postgres` aside; set the new
  tag; `docker compose up -d db`; `docker compose exec -T db sh -c 'psql -U
  "$POSTGRES_USER" -d postgres' < dump.sql` (errors that the bootstrap role and
  database already exist are expected); then `docker compose up -d`. A return to
  the old major is only a restore of that dump.

## Upgrade checklist

Releases are frequent — eight between 2026-08-29 and 2026-09-06. Move the pin
deliberately, not on every tag.

1. Release notes: https://github.com/tymeslot/tymeslot/releases — migrations run
   automatically at boot, so read for data changes, not for commands
2. Compare `start-docker.sh` between the pinned and the new tag; the entrypoint
   wrapper relies on it forwarding the environment to the release:

   ```bash
   gh api -H "Accept: application/vnd.github.raw" "repos/tymeslot/tymeslot/contents/start-docker.sh?ref=v1.39.0" > /tmp/old.sh
   gh api -H "Accept: application/vnd.github.raw" "repos/tymeslot/tymeslot/contents/start-docker.sh?ref=vX.Y.Z" > /tmp/new.sh
   diff /tmp/old.sh /tmp/new.sh
   ```

3. Back up the database and `volumes/data`
4. New digest: `docker buildx imagetools inspect luka1thb/tymeslot:X.Y.Z-slim`
   → `APP_TAG` in `.env.example` and `.env`
5. `docker compose pull && docker compose up -d`
6. `docker compose logs tymeslot-app | grep -E 'migrations completed|Running TymeslotWeb'`
7. Update **Last verified** only after a real booking
   went through

## Diff against upstream

```bash
# The two-container compose file this stack is shaped after
gh api -H "Accept: application/vnd.github.raw" "repos/tymeslot/tymeslot/contents/docker-compose.with-postgres.yml?ref=v1.39.0"
# Every variable the release reads
gh api -H "Accept: application/vnd.github.raw" "repos/tymeslot/tymeslot/contents/.env.example?ref=v1.39.0"
```

## Useful commands

```bash
docker compose logs tymeslot-app --follow
docker compose exec -u 1000 tymeslot-app bin/tymeslot rpc 'Tymeslot.Release.list_admins()'
docker compose exec -u 1000 tymeslot-app bin/tymeslot remote      # IEx on the running node
```
