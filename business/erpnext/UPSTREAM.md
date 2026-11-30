# Upstream Reference

## Source

- **Image:** https://hub.docker.com/r/frappe/erpnext
- **Deployment:** https://github.com/frappe/frappe_docker
- **GitHub:** https://github.com/frappe/erpnext
- **Docs:** https://docs.frappe.io/erpnext
- **License:** GPL-3.0
- **Origin:** India · Frappe Technologies Pvt. Ltd. · non-EU
- **Edition gating:** none — upstream states that ERPNext is 100% open source with no features behind paywalls — https://frappe.io/erpnext/pricing · checked 2026-09-21
- **Commercial model:** no paid edition — https://frappe.io/erpnext/pricing · checked 2026-09-21
- **Decision facts checked:** 2026-09-21
- **Domain:** Business operations
- **Role:** ERP on the Frappe framework: accounting, invoicing, stock, buying, selling, manufacturing, projects and HR
- **Last verified:** 2026-11-08 (16.54.0) — over IPv4: moved from v16.53.0, `ops/create-site.sh` created the site with ERPNext, Administrator logged in through the API, a ToDo created and read back after `down`/`up`, socket.io answering polling and the websocket upgrade (`101`) through Traefik, the refused client answered `403` (docs/labs/stack-refresh/2026-11-08-results.md)

The origin comes from Frappe's cloud and enterprise terms, which name Frappe
Technologies Pvt. Ltd. and place arbitration in Mumbai. The licence is the
repository's licence file; the pricing page describes the self-hosted edition as
AGPL-3.0. The Frappe framework underneath is MIT.

## What we use

- `frappe/erpnext:v16.60.0` — one image for every role, published for amd64 and
  arm64. Upstream's compose pins `platform: linux/amd64`; this stack does not.
- `mariadb:11.8.10` (upstream's compose uses `mariadb:11.8`) and `redis:8.12.0-alpine` (upstream pins `8.6-alpine`).
- frappe_docker's `compose.yaml` with `overrides/compose.mariadb.yaml` and
  `overrides/compose.redis.yaml`: the same ten services.

## What we changed and why

| Change | Reason |
|--------|--------|
| Bind mounts, and the configurator creates `common_site_config.json` when missing | The image seeds an empty file only into a named volume. A bind mount starts empty, and `bench set-config` fails without the file — measured |
| MariaDB creates the site's database and user; the site is created with `--no-setup-db` | Upstream creates the site with the MariaDB root password on the command line. Here Frappe uses the site's own user and never receives the root password |
| Redis with a password | Upstream's two instances have none. The password sits in a config file on tmpfs rather than in the process list; Frappe's Redis URLs in `common_site_config.json` carry it |
| Frappe's command runner instead of `bench` for commands with passwords | `bench` writes every command line to `logs/bench.log` — measured: the Redis password, the database password and the Administrator password were in it after the upstream-style commands. `python -m frappe.utils.bench_helper frappe …` from `sites/` is what `bench` itself runs |
| `read_only` on every Frappe role; tmpfs on `config/` and `config/pids` | Frappe takes file locks in `config/`, which fails on a read-only root — measured. `bench` treats the directory as a bench only while `config/pids` exists — measured: "No such command" without it |
| tmpfs on nginx's `conf.d`, `/var/lib/nginx` and `/run`, mode 1777 | `nginx-entrypoint.sh` writes the site configuration at start; nginx needs its temp paths and PID file |
| `FRAPPE_SITE_NAME_HEADER` set to the site name | One site, answered whatever Host header arrives |
| `UPSTREAM_REAL_IP_ADDRESS: 0.0.0.0/0` | The client address comes from Traefik's `X-Forwarded-For` |
| Egress only for the backend and the queue workers | Nothing else calls out |
| Healthchecks: TCP for nginx, Gunicorn and Socket.IO; the process for workers and scheduler | The image ships no `healthcheck.sh`, although upstream's operations page refers to one |
| No backup-cron override | Upstream's runs Ofelia with the Docker socket |
| `APP_TRAEFIK_ACCESS=access-vpn` | A company's books in one place |
| `config/nginx-socketio.conf`: a second listener on 8081 for `/socket.io`, with `Origin http://$host:8080`, and the site name as a network alias of the frontend on `app-internal` | The realtime service authenticates a socket by fetching `<Origin>/api/method/frappe.realtime.get_user_info`. The image's nginx puts the public URL in `Origin`, which a container on `app-internal` cannot reach — every socket was refused with `Unauthorized: TypeError: fetch failed`. Upstream's own compose leaves that container on a network with a way out; this keeps the isolation and gives it an address that exists |

## PDF printing under load (2026-11-15)

Against `docker-compose.local.yml` at `v16.54.0` (Frappe 16.55.2), with the
production limits applied to the backend and the queue workers. PDFs of a ToDo in
the Standard format were requested through `download_pdf`, 1, 2, 4, 8 and 12 at
once. Processes and threads were sampled from the backend's cgroup:

- Chromium is the default generator (`pdf_generator` in Print Settings).
  wkhtmltopdf failed in this setup: it fetches the stylesheets through the site's
  `host_name`, which the local file sets to `http://localhost:8080`, unreachable
  from the container.
- `download_pdf` carries Frappe's concurrency limit: half of Gunicorn's
  workers × threads, four here. Further requests wait 10 seconds for a slot, then
  answer `503 Server is busy`.
- A PDF takes about 65 processes and threads beyond Gunicorn's 16. PDFs that start
  while no Chromium runs start one each: 75, 135, 253 and 262 at 1, 2, 4 and 8 on a
  new site. Once warm, the same load stayed between 75 and 173.
- At `pids: 200`, four PDFs at once on a new site reached the limit: 38 forks
  refused, the four requests ended in `504` after 120 seconds, and 120 to 194
  processes and threads of Chromium stayed behind. The renders kept their slots,
  so every later PDF, one at a time and minutes later, answered `503`; other
  requests were answered normally. Only a restart of the backend recovered it.
- At `pids: 512` the limit was not reached (`pids.events` max 0; peak 268), and
  memory peaked at 671 MiB of 2 GiB.
- Frappe's start-up wait reads Chromium's stderr line by line, so its
  `chromium_start_timeout` does not apply while no line arrives. On a new site, 2 of 8
  PDFs at once hung until Gunicorn's 120-second timeout at `pids: 512`, and 3 of
  12 without any limit; each left a Chromium behind. Printing then recovered by itself: the next 37
  PDFs answered `200`.
- In a queue worker, one PDF took 66 processes and threads at most, against a
  limit of 100. The workers run one job at a time.

**Outside this verification:** the production compose behind Traefik; print
formats other than Standard; bulk PDF export; PDFs sent with email.

## The realtime service's session check (2026-09-23)

Frappe's realtime server (`realtime/middlewares/authenticate.js`) authenticates a
socket by fetching `<Origin>/api/method/frappe.realtime.get_user_info` with the
session cookie. The image's nginx template sets `Origin` to
`$proxy_x_forwarded_proto://${FRAPPE_SITE_NAME_HEADER}` — the public URL — and
the websocket container sits on `app-internal` only, where that address does not
resolve and could not be reached if it did.

`config/nginx-socketio.conf` serves `/socket.io` from a second listener on 8081
and sends `Origin http://$host:8080` instead. The frontend carries the site name
as a network alias on `app-internal`, so that address exists there; `Host` still
carries the site name, so the backend resolves the site as it does for any other
request, and `X-Frappe-Site-Name` keeps the namespace check happy. Traefik routes
`/socket.io` to 8081 and everything else to 8080.

Measured from inside the websocket container, with a session opened through the
same internal address, the same handshake against both listeners:

```text
port 8080 (the image's own block): 44 … {"message":"Unauthorized: TypeError: fetch failed"}
port 8081 (this listener):         40 … {"sid":"…"}     — the namespace connected
```

`GET /api/method/frappe.realtime.get_user_info` through the internal address
answered `200` where the same call had failed to connect at all.

Checked in a browser afterwards, through the route: the desk's realtime socket
connects over the websocket transport, stays connected, and reconnects when asked
to. The desk loaded in 66 requests, with the company and the customer in place.

**Outside this verification:** a scheduled job's first run after the time-zone delay;
email; reports and printing; the queues under load.

## Verification performed (2026-09-22)

Behind Traefik with TLS, with the shipped `acc-tailscale` and `sec-2`:

- All services `healthy` about two minutes after the first `up`; the configurator
  exited `0`
- `ops/create-site.sh` created the site in 137 s; a second run changed nothing;
  `logs/bench.log` contained no password
- A client outside the access policy's ranges got `403`, over IPv4 and IPv6
- Login as Administrator, then the setup wizard in the browser: language,
  country, time zone and currency; a user; the persona questions; company and
  chart of accounts — "Complete Setup" took 42 s and opened the desk (67
  requests, no `429` under `sec-2`)
- The site had been created with the scheduler off (`*** Scheduler is disabled
  ***`); after the wizard `enable_scheduler` was `1`
- The scheduler delay as the README describes: with the site switched to a zone
  30 minutes behind Asia/Kolkata, the 82 scheduled job types carried creation
  times ahead of the site's clock, and no scheduled job ran for the 22 minutes
  observed after the wizard. The first run after the delay was not waited for
- A customer created with the desk's own client API and listed at `/app/customer`
- The realtime socket did not connect (`Unauthorized: TypeError: fetch failed`,
  see above); polling and the websocket upgrade themselves answered through the
  route
- Company and customer unchanged after `docker compose down` and `up`
- Backup as the README describes (737 tables); restore into an empty database in
  12 s, the archive unpacked, ownership restored — site, company and customer back

**Outside this verification:** a scheduled job's first run after the delay; email;
reports and printing; the queues under load.

## Verification performed (2026-09-21)

Against the production `docker-compose.yml` (Docker Secrets, `app-internal`) on a
throwaway `proxy-public` network without Traefik. `volumes/sites`, `volumes/logs`,
`volumes/mysql` and `volumes/redis-queue` were Docker volumes owned as
`ops/init.sh` and the `chown` lines leave them:

- The nine long-running services came up healthy on read-only roots; the
  configurator exited 0 after writing the database host and both Redis URLs
- `ops/create-site.sh` created the site in 4 minutes 25 seconds with the
  database user MariaDB created; a second run reported "already created"
- Neither the Administrator password nor the MariaDB root password was in any file
  under `sites/` or `logs/`, or in a database dump. The database password was only
  in `site_config.json`, the Redis password only in `common_site_config.json`
- Without a session, `/app` redirected to the login and the REST API answered 403.
  A wrong password returned 401; the right one logged in. Sign-up was refused:
  "Sign Up is disabled"
- Once the desk was loaded, a POST without the CSRF token was refused
  (`CSRFTokenError`, 400); with the token it created the record
- The setup wizard completed through its own endpoint (company, country, currency,
  time zone); a customer created through the REST API was in the database;
  Socket.IO answered through nginx
- The queue workers ran the jobs the wizard queued. After the wizard set
  Europe/Vienna, the next scheduled runs lay 3 hours 17 minutes ahead of the
  site's clock, because the job types were created in Asia/Kolkata; with one job
  made due by setting its last run back, the scheduler container queued it on its
  next tick and a worker ran it
- After `docker compose down` and `up`: all services healthy, the customer still
  there, login working
- Hardening from `docker inspect`: the Frappe roles as uid 1000, read-only,
  `cap_drop: ALL`, no capability added; Redis as uid 999, read-only; no published
  port; no secret value in the configured environment; `app-internal` internal;
  egress only for the backend and the queue workers
- `docker-compose.local.yml` created its site; login answered 200, a wrong
  password 401
- Seen once, on a first start: two Frappe containers relinking `sites/assets` at
  the same moment — the second failed on the read-only root and started cleanly on
  its automatic restart

**Outside this verification:** Traefik routing and TLS; the desk in a browser; accounting
documents, stock and reports; email; PDF printing (measured on 2026-11-15, above); an image upgrade with
`bench migrate`; backup and restore; more than one site.

## Version notes

- Moved to `v16.60.0` (ERPNext released 2026-11-17; image pushed 2026-11-19, index
  digest `sha256:3847babae025dae001e638b7fc5503c944fd968216b3074e60edfcc240fb2db6`)
  on 2026-11-23. The image carries Frappe 16.60.2 and frappe_docker's nginx template
  from commit d34f0f92 (2026-11-19), so it fixes both:
  GHSA-94mh-qq29-qwrf (high, frappe_docker, fixed in v4.3.0: the template's
  `/files/` rule that adds `Content-Disposition: attachment` to SVG, HTML and XML was
  case-sensitive, so a public upload named `poc.SVG` was served inline and ran script
  in the site origin; any logged-in user who can attach a file could plant it) and
  GHSA-vwqr-4mjv-ffrm (high, Frappe, fixed in 16.60.1: email endpoints let any
  authenticated user, a Website User included, send mail through the site's email
  account under another sender; upstream reports it exploited). Both reach this
  stack, which serves through the image's own nginx template. Measured on the local
  file: on `v16.54.0` a public `poc.SVG` answered `Content-Type: image/svg+xml` with
  no `Content-Disposition`; on `v16.60.0` the same file answers
  `Content-disposition: attachment`. The tag was pushed again at 2026-11-19 22:01
  UTC from the frappe_docker build that contains the fix; `docker compose pull`
  fetches that image. v16.55 to v16.60 list no breaking change in configuration;
  v16.60 adds Insights dashboards (upgraded sites keep the classic ones until the
  setting changes) and Frappe 16.60 adds Flow, an AI assistant whose daemon keeps
  its runtime files in `/home/frappe/frappe-bench/flow-server`. On this read-only
  image filesystem the daemon does not start: `bench migrate` prints `flow server
  not running: [Errno 30] Read-only file system` and exits `0`. Flow stays
  unavailable in this stack; nothing else depends on it. `bench --site … migrate`
  applies the schema changes (checklist step 5). Upgrade tested on the local file:
  a site created on `v16.54.0` with a ToDo, then `v16.60.0` and `migrate`: exit 0,
  login `200`, the ToDo read back, socket.io polling `200`. Sources:
  https://github.com/frappe/frappe_docker/security/advisories/GHSA-94mh-qq29-qwrf,
  https://github.com/frappe/frappe/security/advisories/GHSA-vwqr-4mjv-ffrm,
  https://github.com/frappe/frappe_docker/commit/d34f0f92a1,
  https://github.com/frappe/erpnext/releases/tag/v16.60.0,
  https://github.com/frappe/frappe/releases/tag/v16.60.0
- Moved to `v16.54.0` on 2026-11-08. Fixes, among
  them a migration error with Asset Depreciation Schedules on older sites; no
  configuration change. The nginx configuration forwards `Upgrade` on the
  `/socket.io` locations only (checked for FA-12).
- Moved to `v16.53.0` on 2026-11-05 (released 2026-10-28). The step from v16.37 to v16.50 is upstream's coordinated
  renumbering of Frappe, ERPNext and HRMS, not a skipped range. Breaking
  changes listed: v16.36.0 adds access checks to several actions and record
  lookups and carries the new role grants into customized permissions;
  v16.50.0 checks user permissions on records used in accounting, stock,
  asset, manufacturing and project actions and changes role access for
  Payment Terms Template, POS Invoice, Serial and Batch Bundle and Address.
  Users can lose actions they had; nothing changes in the configuration.
  `bench --site … migrate` applies the schema changes (checklist step 5).
  From v16.50 the images come from frappe_docker after its Debian trixie move:
  the `frappe` user (uid 1000) now has primary group 0, the entrypoints set
  `umask 0002` and add an `/etc/passwd` entry for an arbitrary uid.
  frappe_docker also changed two settings this stack follows:
  `chromium_path` points at `/usr/lib/chromium/chromium-headless-shell`,
  because `/usr/bin/chromium-headless-shell` is a wrapper script and Frappe
  ended only the wrapper, leaving a Chromium process tree behind after each PDF;
  and MariaDB runs with `--innodb-snapshot-isolation=OFF`, because 11.8 enables
  it by default and Frappe background jobs then fail with error 1020.
  No ERPNext advisory names a fix after v16.35.0; the move clears CRITICAL
  findings in the image scan.
- Moved `redis` from `8.6-alpine` to `8.10.3-alpine` on 2026-11-05; across 8.8 and 8.10, minor releases of the same major with no
  breaking change listed (they add commands, compact hashes and performance work).
  Redis does not load data files written by a newer version, so a rollback needs the
  backup of the Redis data. Security fixes in the 8.10 line: CVE-2026-62356 (8.10.1,
  heap write when loading a Count-min sketch from an RDB file), queued `MULTI`
  commands keeping access to keys whose ACL permission was revoked (8.10.2), and a
  cluster-bus overflow that needs cluster mode (8.10.3). frappe_docker's
  `overrides/compose.redis.yaml` still pins `redis:8.6-alpine` (set 2026-04-21, when
  8.6 was the newest line) and says nothing against 8.10, so this stack now runs
  ahead of upstream's pin. This service starts as UID 999 through its own
  `config/redis-entrypoint.sh`, which execs `redis-server` directly, so the image
  entrypoint's privilege handling and module loading do not apply; no compose
  change. Sources: https://github.com/redis/redis/releases/tag/8.10.0,
  https://github.com/redis/redis/releases/tag/8.10.3,
  https://github.com/frappe/frappe_docker/blob/main/overrides/compose.redis.yaml
- Moved `redis` to `8.12.0-alpine` on 2026-11-30 (released 2026-11-22), a new minor of
  the same major. The release notes list new commands, more compact encodings and bug
  fixes, and no breaking change. Redis does not load data files written by a newer
  version, so a rollback needs the backup of the Redis data. 8.12.0 read an 8.10.3 data
  directory unchanged: several key types, a TTL, RDB and AOF. Source:
  https://github.com/redis/redis/releases/tag/8.12.0

## Upgrade checklist

1. Read the release notes: https://github.com/frappe/erpnext/releases
2. Back up the database, `volumes/sites` and `.secrets/`
3. Bump `APP_TAG` in `.env.example`, and `DB_TAG` / `REDIS_TAG` if frappe_docker's
   compose moved
4. `docker compose pull && docker compose up -d`
5. Apply the new release's migrations, upstream's step (not exercised here):
   `docker compose exec erpnext-backend bench --site "$SITE_NAME" migrate`
6. Log in and open the desk
7. Add **Last verified** only if the
   upgrade was exercised on a real install
