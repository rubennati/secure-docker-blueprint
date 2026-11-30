# ERPNext

ERP for small and mid-sized businesses on the Frappe framework: accounting,
invoicing, stock, buying, selling, manufacturing, projects and HR. Upstream:
[ERPNext](https://github.com/frappe/erpnext), deployed the way
[frappe_docker](https://github.com/frappe/frappe_docker) deploys it.

Project, source, licence and origin: [`UPSTREAM.md`](UPSTREAM.md).

## Architecture

```text
Internet → Traefik (TLS) ─┬→ erpnext-frontend :8080 (nginx)   everything else
                          └→ erpnext-frontend :8081 (nginx)   /socket.io
                                  │
                     app-internal (internal: true)
                                  │
   erpnext-backend :8000 (Gunicorn) · erpnext-websocket :9000 (Socket.IO)
   erpnext-queue-short · erpnext-queue-long · erpnext-scheduler
   erpnext-configurator (runs once) · db (MariaDB 11.8)
   redis-cache · redis-queue

app-egress: erpnext-backend and both queue workers
```

One image runs every Frappe role.

## Setup

```bash
cp .env.example .env            # host name
ops/init.sh                     # secrets and the mounted paths
sudo chown -R 1000:1000 volumes/sites volumes/logs
sudo chown -R 999:999 volumes/redis-queue
docker compose up -d
ops/create-site.sh              # a few minutes
```

`ops/create-site.sh` creates the Frappe site `SITE_NAME` — the host name — and
installs ERPNext into it. It runs upstream's `new-site` against the database and
user MariaDB created from the Docker Secrets, so Frappe never receives the MariaDB
root password. The passwords are read inside the container. A second run reports
that the site exists and changes nothing.

Log in as `Administrator` with the password in `.secrets/admin_pwd.txt`. The first
login opens the setup wizard — company, country, currency, time zone, fiscal year.

## Scheduled jobs start hours after setup

Frappe creates a new site in its default time zone, Asia/Kolkata, and records when
each scheduled job type was created in that zone. When the setup wizard switches
the site to another zone, those times lie ahead of the site's clock, and no
scheduled job runs until the clock passes them — the email queue included. The
wait is the difference between the two zones, counted from the site's creation:
3 hours 30 minutes for Central European Summer Time. Upstream behaviour; it
resolves itself. The site is created with the scheduler switched off; the setup
wizard switches it on.

## Live updates go through a second listener

The realtime service checks each browser session by calling the site at the
address in the request's `Origin` header. The image's own nginx puts the public
URL there, which a container on `app-internal` cannot reach: every socket was
refused with `Unauthorized: TypeError: fetch failed`, and the desk ran without
pushed notifications, list refreshes or progress bars.

`config/nginx-socketio.conf` adds a second listener on port 8081 that serves
`/socket.io` alone and sends an `Origin` that exists on `app-internal`: the
frontend itself, under the site's own name, which the compose file adds as a
network alias. Traefik routes `/socket.io` to that port; everything else stays on
8080. The site name travels in `Host`, so the backend resolves the site the same
way as for any other request.

## PDF printing

Frappe renders PDFs with Chromium; wkhtmltopdf, still selectable in Print
Settings, is deprecated upstream and leaves with v17. Each PDF starts a Chromium of
about 65 processes and threads in the backend container, and Frappe renders at
most half of Gunicorn's workers × threads at once — four with this stack's two
workers and four threads. PDFs that start together each start their own Chromium:
262 processes and threads at four or more, measured. The backend's `pids: 512`
leaves room for that; at 200 Chromium could not start, the renders hung, and every
later PDF answered `503 Server is busy` until the backend restarted. Raising the
workers or threads raises the need by about 65 for every two. The queue workers
render one PDF at a time, 66 measured against their 100.

**Known upstream issue:** Frappe waits for Chromium's start-up line without a
timeout. When Chromium does not print it, the request hangs until Gunicorn ends it
after 120 seconds and answers `504`; the Chromium it started stays behind. Seen on a
new site in 2 of 8 PDFs requested at once, and in 3 of 12 without any limit. Printing
recovers by itself once Gunicorn has ended the request. If PDFs keep answering
`503 Server is busy`, restart the backend:

```bash
docker compose restart erpnext-backend
```

## What is mounted

| Path | Holds |
|---|---|
| `volumes/sites` → `sites/` | Site and common configuration, uploaded files, backups made by `bench` |
| `volumes/logs` → `logs/` | Frappe's logs |
| `volumes/mysql` | The database |
| `volumes/redis-queue` | The job queue |

The static assets come from the image: every container relinks `sites/assets` to
them at start, so a new image brings its own.

## Security notes

- **MariaDB root password.** Used by MariaDB alone. The site gets the database and
  user the MariaDB entrypoint creates.
- **Passwords Frappe keeps in files.** `sites/<site>/site_config.json` holds the
  site's database password, `sites/common_site_config.json` the Redis password —
  Frappe reads both from there. The Administrator password is stored only as a
  hash.
- **`bench` logs its command lines.** Every `bench` invocation is written to
  `logs/bench.log`, arguments included. The configurator and `ops/create-site.sh`
  call Frappe's command runner directly, so no password reaches the log. A `bench`
  command typed by hand with a password argument does.
- **Encryption key.** Frappe adds `encryption_key` to `site_config.json` the first
  time it encrypts a value. Encrypted values are unreadable without it.
- **Sign-up is off.** Self-registration is refused until it is switched on in
  Website Settings.
- **Hardening.** Every Frappe role runs as uid 1000 with `read_only`,
  `cap_drop: ALL`, `no-new-privileges` and no capability added back; Redis runs as
  uid 999, read-only, with a password. No port is published.
- **Network.** The database, both Redis instances, Socket.IO and the scheduler
  have no route out. The backend and the queue workers reach outward for email,
  webhooks and integrations.
- **Client addresses.** nginx takes the client address from `X-Forwarded-For`
  sent by any address on its networks, which are reachable only by Traefik and the
  stack's own containers.

## Status

Run behind Traefik with TLS on 2026-09-23 (v16.35.0): the site created, the setup
wizard, a customer, live updates over the websocket, a restart, and the restore
below. Full log in
[`UPSTREAM.md`](UPSTREAM.md#verification-performed-2026-09-22).

## Try it locally

```bash
cp .env.local.example .env.local
ops/init.sh
sudo chown -R 1000:1000 volumes/sites volumes/logs
sudo chown -R 999:999 volumes/redis-queue
docker compose -f docker-compose.local.yml --env-file .env.local up -d
COMPOSE_FILE=docker-compose.local.yml ENV_FILE=.env.local ops/create-site.sh
# http://localhost:8080 — Administrator, password in .secrets/admin_pwd.txt
docker compose -f docker-compose.local.yml --env-file .env.local down
```

The port binds to `127.0.0.1`; Traefik and the Docker Secrets mechanism are not
used. It mounts the same `volumes/`, so run one at a time. The database is the
exception: a named volume, because Frappe needs case-sensitive table names and a
bind mount from a case-insensitive filesystem does not give them.

## Backup

Back up the database, `volumes/sites` and `.secrets/`:

```bash
docker exec erpnext-db sh -c 'mariadb-dump -u"$MYSQL_USER" -p"$(cat /run/secrets/DB_PWD)" "$MYSQL_DATABASE"' > erpnext.sql
sudo tar -czf erpnext-files.tar.gz volumes/sites .secrets
```

Restore into an empty database with `mariadb`, unpack the archive, restore the
`1000:1000` ownership on `volumes/sites`, and run `docker compose up -d`. Without
the original `site_config.json` the encrypted values in the database cannot be
read.

## Open findings

<!-- findings:start — generated by scripts/ci/lifecycle-report.py from upstream-status.json; edit the text around it -->

**Findings in the upstream images** at the pin `v16.60.0` — upstream has released `v16.61.0` since. Scanned 2026-11-30; counted are findings with a published fix, as CRITICAL · HIGH. They come with the images as upstream publishes them.

| Image | Base system | Libraries | Programs |
|---|---|---|---|
| `frappe/erpnext:v16.60.0` | 2 · 314 | 2 · 63 | 4 · 47 |
| `mariadb:11.8.10` | — | — | 1 · 25 |
| `redis:8.12.0-alpine` | — | — | — |

<!-- findings:end -->

The pinned image, `frappe/erpnext:v16.60.0`, ships with 8 CRITICAL vulnerabilities that have published fixes: six in the asset-build tooling under frappe's `node_modules` (loader-utils, shell-quote, and an old Go runtime inside esbuild) and two in Debian's Chromium (CVE-2026-118333, CVE-2026-118337), the headless browser that renders print formats to PDF. v16.60.0 is the newest v16 release.

**Risk:** the build tools produce the front-end assets and are not part of the running web or worker processes. Chromium renders the stack's own documents, so reaching it needs content an authenticated user can place in a print format or document; whether that is enough has not been checked. Keep print-format editing to trusted accounts and watch for the next v16 release.

The MariaDB image, `mariadb`, carries one CRITICAL finding, CVE-2025-68121, in the Go runtime of `gosu`, the helper that drops root privileges at start. Every current image of this line ships the same gosu build, and its maintainer has not rebuilt it with a fixed Go.

**Risk:** the flaw is in TLS session resumption, and gosu opens no network connection, so it is not reached. The finding clears when upstream ships a rebuilt gosu.
