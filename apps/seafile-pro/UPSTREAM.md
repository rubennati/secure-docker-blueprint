# Upstream Reference

## Source

- **Repo:** https://manual.seafile.com/13.0/docker/pro/deploy_seafile_pro_with_docker/
- **Config source:** Official Seafile Pro Docker Compose files (inbox/seafile-pro_original)
- **License:** Commercial
- **Use restrictions:** end-user customers may not redistribute it further, the software and its source may not be disclosed or made available to any third party, and derivative works may not be created or distributed — https://manual.seafile.com/latest/introduction/seafile_professional_edition_software_license_agreement/ · checked 2026-09-21
- **Commercial model:** per-user subscription; no licence file is needed to run the Pro edition for three users — https://www.seafile.com/en/pricing/ · checked 2026-09-21
- **Decision facts checked:** 2026-09-21
- **Origin:** China · Seafile Ltd · non-EU
- **Domain:** Files, wiki and collaboration
- **Role:** File sync and share, professional edition
- **Note:** Commercial license — self-hosting permitted under the paid plan. Chinese company: data stored on self-hosted instances is under your jurisdiction, but the vendor itself is subject to Chinese law.
- **Last verified:** 2026-11-08 (13.0.29) — over IPv4: the administrator from `.env`, a library created and a PDF uploaded through the API, downloaded byte-identical after `down`/`up`, all nine services up including ClamAV and SeaSearch, the refused client answered `403`; 14.0 not taken — a beta per the repository's note (docs/labs/stack-refresh/2026-11-08-results.md)

## What we use from upstream

| File | Used as | Notes |
|------|---------|-------|
| `seafile-server.yml` | Adapted | Caddy → Traefik, Blueprint naming, ClamAV config mount |
| `seadoc.yml` | Adapted | Caddy labels → Traefik labels |
| `notification-server.yml` | Adapted | Caddy labels → Traefik labels |
| `md-server.yml` | Adapted | Caddy labels removed (internal only) |
| `thumbnail-server.yml` | Adapted | Caddy labels → Traefik labels |
| `seasearch.yml` | Adapted | Blueprint naming |
| `clamav.yml` | Adapted | Blueprint naming |
| `elasticsearch.yml` | Adapted | Not in COMPOSE_FILE — SeaSearch replaced it upstream. Converted to the blueprint schema so the swap below actually works |
| `seafile-ai.yml` | Adapted | Not in COMPOSE_FILE — optional, `ENABLE_SEAFILE_AI` |

## What we changed and why

| Change | Reason |
|--------|--------|
| Caddy → Traefik labels | Blueprint uses Traefik, not Caddy |
| Traefik priority=1 on main router, priority=100 on sub-services | Prevents main router from catching /thumbnail, /notification, /sdoc-server paths |
| `APP_TRAEFIK_LIMIT=limit-sync` | The sync client runs three upload and three download threads and issues one request per block, through the main router. Above the 125 requests per second of `limit-standard` a sync of many small files is answered `429` and fails; `limit-sync` allows 1000 |
| `seafile-net` → `app-internal` (internal) + `proxy-public`, and `app-egress` for ClamAV and Seafile AI | Blueprint network schema; only the two services that need the internet get a way out |
| Passwords and keys as Docker Secrets, exported by `config/secrets-env.sh` | Seafile reads them from the environment only, without a `_FILE` variant; the wrapper exports them in front of each service, and `my_init` passes them on |
| Container names → variables | Blueprint standard |
| Image names hardcoded, tags as variables | Blueprint standard |
| `security_opt: no-new-privileges` | Blueprint security baseline |
| `restart: always` → `unless-stopped` | Blueprint standard |
| `redis: condition: service_healthy` | CE learning — prevents race conditions |
| `start_period: 180s` for seafile | CE learning — first start takes long |
| Memcached removed | Pro uses Redis only |
| SeaSearch instead of Elasticsearch | Recommended by Seafile, lightweight |
| `seahub_custom.py` Pattern | For OnlyOffice + Metadata + Thumbnail Config |
| `clamd-remote.conf` mounted as `/etc/clamav/clamd.conf` | ClamAV runs in separate container, needs TCP connection |
| `config/entrypoint.sh` injects configuration only | Secrets are `config/secrets-env.sh`'s job, which writes no file and so runs in every container |
| `seafile-ai` pinned to `13.0.10` instead of upstream's `13.0-latest` | A moving tag changes the image under an unchanged file. `13.0.10` is the newest 13.0 release — still so on 2026-11-05, there is no newer 13 image; `13.0-latest` pointed to the same digest on 2026-09-22 |
| `SEAFILE_SERVER_HOSTNAME: 127.0.0.1:8001` in `docker-compose.local.yml` | First-boot setup (`setup-seafile-mysql.py`, 13.0.21) accepts only a host name that contains a dot. On `localhost:8001` it exits with status 255 before it writes a file or opens the database, Seahub never starts, and the stack answers `502`. Seahub builds `SERVICE_URL` and `FILE_SERVER_ROOT` from this value, so the local stack is opened at the same address |

## Known limitations

- **One restart needed after first start**: `docker compose restart seafile-pro-app` triggers automatic config injection for seahub_settings.py, seafevents.conf, and seafile.conf. No manual editing needed.
- **SeaDoc/Thumbnail Nginx check**: These containers check for Nginx/Caddy on startup. With Traefik, they need to be in `proxy-public` network with Traefik labels to pass this check.
- **SEAHUB_DB_NAME is permanent**: Database names are chosen on first init. Changing `SEAHUB_DB_NAME` in `.env` after first start does not rename the database — it causes a mismatch. Migration requires manual database work.
- **`DB_USER` may not control the actual MariaDB username**: On Seafile Pro 13.0, the database user created during first init was `seafile` regardless of the `DB_USER` value in `.env`. Operators setting a custom `DB_USER` (e.g. `seafileu`) should verify the actual MariaDB username after first boot — the configured value may be silently ignored. The `.env.example` defaults to `DB_USER=seafile`, which matches observed behaviour.

## Setup and verification

Owned by [`README.md`](README.md#quick-start) — the first start, the config
injection with its one-time markers, and the checks after startup. Deeper
diagnostics are under [Troubleshooting & Verification](#troubleshooting--verification) below.

## OnlyOffice integration

`ONLYOFFICE_HOST` expects a hostname only — no `https://`, no trailing slash. The Compose
file constructs the full URL: `https://${ONLYOFFICE_HOST}`. This becomes `ONLYOFFICE_URL`
in the container environment, and `seahub_custom.py` appends `/web-apps/apps/api/documents/api.js`
to produce the final `ONLYOFFICE_APIJS_URL` written to `seahub_settings.py`.

`ONLYOFFICE_JWT_SECRET` must match the secret on the OnlyOffice server exactly. In this
Blueprint, OnlyOffice's secret lives in `apps/onlyoffice/.secrets/jwt_secret.txt`.

**Network requirements:**

| Who | Must reach | Why |
|---|---|---|
| Browser/client | OnlyOffice (`ONLYOFFICE_HOST`) | Loads the editor JS (`api.js`) and communicates with the editor |
| OnlyOffice server | Seafile's configured hostname (`APP_TRAEFIK_HOST`) | Fetches the document to open and saves it back on close |
| Seafile app container | Not required | Integration is browser-mediated; app only writes config |

The OnlyOffice-to-Seafile path can be public internet, Tailscale, or any direct route.
If DNS for `APP_TRAEFIK_HOST` resolves to a Tailscale address on the OnlyOffice server
(split-DNS), traffic will route via Tailscale automatically — no public internet exposure
required on the Seafile side.

**`APP_TRAEFIK_ACCESS` is a Traefik middleware mode, not a network reachability setting.**
`access-public` removes Traefik's source-IP allowlist; it does not bypass upstream firewalls.
`access-vpn` enforces a source-IP allowlist for requests from the Tailscale CGNAT range
(`100.64.0.0/10`) and ULA range (`fd7a::/16`).

**Known caveat — `access-vpn` source-IP recognition:**
When Traefik receives a connection through Docker published ports, `docker-proxy` may
replace the original source IP with the Docker bridge gateway (`172.17.0.1`) before
Traefik sees the packet. Traefik then cannot match the Tailscale IP range, and
`access-vpn` rejects the request even though the traffic arrived via Tailscale.
The fix is to make `proxy-public` dual-stack so the client's IPv6 source address
survives to the allowlist — `TROUBLESHOOTING.md` §4.4 carries the daemon
prerequisites, the overlay and how to verify it. `access-public` was the earlier
workaround here; it removes Traefik's IP check for every caller and is only
defensible while an upstream firewall independently blocks public inbound 80/443.

**On the OnlyOffice server**, the Seafile domain must be added to `ONLYOFFICE_ALLOWED_ORIGINS`
so browsers are permitted to embed the editor in an iframe. This is a CSP `frame-ancestors`
directive — any origin not listed is rejected by the browser even if the JWT is valid.
See `apps/onlyoffice/.env.example` for the format:

```env
ONLYOFFICE_ALLOWED_ORIGINS=https://files.example.com
```

**Changes to `ONLYOFFICE_ALLOWED_ORIGINS` require container recreation** on the OnlyOffice
server (`docker compose up -d --force-recreate`), not just a restart. The value is embedded
in a Traefik label at container creation time and is not re-read on restart.

## Elasticsearch alternative

If you need Elasticsearch instead of SeaSearch:

1. Replace `seasearch.yml` with `elasticsearch.yml` in `COMPOSE_FILE`
2. Set permissions: `mkdir -p volumes/elasticsearch && chmod 777 volumes/elasticsearch` — this is the path the compose file mounts
3. In `seafevents.conf`: remove `[SEASEARCH]` section, set `[INDEX FILES] enabled = true`
4. See: https://manual.seafile.com/13.0/docker/pro/deploy_seafile_pro_with_docker/

## Version notes

- Moved to `13.0.29` on 2026-11-05. `APP_TAG`
  (`seafile-pro-mc`) from 13.0.21 to 13.0.29, `NOTIFICATION_TAG` from 13.0.10 to
  13.0.29, `MD_TAG` from 13.0.20 to 13.0.28 (the newest 13.0 tag of
  `seafile-md-server`), `THUMBNAIL_TAG` from 13.0.20 to 13.0.29, `SEADOC_TAG` from
  2.0.9 to 2.0.11 (newest 2.0 tag, the line the Seafile 13 manual names with
  `2.0-latest`). The previous images carried CRITICAL Trivy findings, mostly in OS
  packages. `seafile-ai` stays at `13.0.10`: there is no newer 13 image, so its
  findings remain until the stack moves to a stable 14. Breaking changes: none
  listed. The changelog (https://plus.seafile.com/wiki/publish/seafile-wiki/5L80/)
  names no configuration change, renamed or removed variable, manual step or
  migration between 13.0.22 and 13.0.29 apart from a new, unnamed md-server
  option for the profile feature (13.0.24), not set here. Behaviour changes to
  know: deactivated users can no longer authenticate with a WebDAV password
  (13.0.25), read-only repository API tokens can no longer batch-write (13.0.28).
  Upgrade steps: the checklist below; schema changes run on the first start.
  Advisories, from upstream's security page
  (https://plus.seafile.com/wiki/publish/seafile-wiki/O50D/): 13.0.29 fixes
  cross-site scripting, privilege bypass, unauthorised access and resource
  exhaustion, an SQL injection in the API, an SSRF in the markdown-to-SDoc
  conversion, and a flaw that allowed filesystem objects to be overwritten and
  the folder-share boundary to be bypassed; 13.0.28, 13.0.27 (SAML
  authentication, CAN-2026-2034155), 13.0.25, 13.0.23 and 13.0.22 carry earlier
  fixes this move also takes in. No CVE IDs are given for 13.0.29. Seafile 14.0 is
  not taken: the changelog lists its only release as "14.0.9 beta (2026-10-14)",
  so the stack stays on the stable 13 line.
- The Elasticsearch image in `elasticsearch.yml` (the optional search backend,
  not in `COMPOSE_FILE`) moved from `8.15.0` to `8.19.23` on 2026-11-05. 8.19.23 (image built 2026-10-26) is the newest release
  of the 8 line; the Seafile 13 manual ships `elasticsearch:8.15.0` and names
  Elasticsearch 8.x since Seafile 10, and its upgrade notes for 13.0 say the
  Elasticsearch version did not change. Elasticsearch 9 is not taken: Seafile
  does not name it. Within one major, 8.19 reads the indexes 8.15 wrote, and the
  index is rebuildable in any case. The four settings the service sets
  (`discovery.type`, `bootstrap.memory_lock`, `ES_JAVA_OPTS`,
  `xpack.security.enabled`) are unchanged in 8.19; no compose change. CRITICAL
  Trivy findings 5 -> 0 (netty-handler, Tika's PDF parser module, Bouncy
  Castle). Sources: https://manual.seafile.com/13.0/upgrade/upgrade_notes_for_13.0.x/,
  https://www.elastic.co/guide/en/elasticsearch/reference/8.19/es-release-notes.html
- `SEASEARCH_TAG` moved from `1.0.3` to `1.0.8` on 2026-11-05 (held at `1.0.3` on 2026-10-31 while the pairing was open). The
  Seafile 13 manual (https://manual.seafile.com/13.0/setup/use_seasearch/)
  defaults to `seafileltd/seasearch:1.0-latest`, which points at `1.0.8`.
  Upstream (https://github.com/seafileltd/seasearch) publishes no release notes
  for 1.0.5 to 1.0.8; the GitHub releases end at 1.0.4, which removed the web UI.
  The commits between the tags include "Fix security issues" (#66) and "Fix the
  vulnerable dependency" (#81), no advisory IDs given; log rotation; an HNSW
  vector index and lazy loading of indexes; `ZINC_PROMETHEUS_ENABLE` renamed to
  `SS_PROMETHEUS_ENABLE`; `SS_SERVER_MODE` replaced by `SS_CLUSTER_ENABLE` —
  neither is set here. A diff of `pkg/config/config.go` between the two tags
  shows every `SS_*` variable `seasearch.yml` sets still exists
  (`SS_MAX_OBJ_CACHE_SIZE`, `SS_STORAGE_TYPE`, `SS_LOG_TO_STDOUT`, `SS_LOG_DIR`,
  `SS_LOG_LEVEL`); `SS_FIRST_ADMIN_USER` and `SS_FIRST_ADMIN_PASSWORD` are read
  outside that file and were not checked.
- `CLAMAV_TAG` (`clamav/clamav`) moved from `1.4` to `1.5` on 2026-11-05
  . `1.5` points at 1.5.4 (2026-08-07), the newest
  stable feature release; `1.4` is upstream's long-term line, which still gets
  security fixes (1.4.6). The tag keeps the minor precision the stack used.
  Seafile reaches clamd over TCP (`config/clamd-remote.conf`), and the 1.5 notes
  change nothing on that path: no option is removed or renamed and no
  `clamd.conf` or `freshclam.conf` change is required. Behaviour changes in
  1.5.0: freshclam also downloads `.sign` files next to each database and diff,
  the clean-file cache hashes with SHA2-256 instead of MD5, and FIPS mode is
  detected and enforced when the host runs in it. Advisories: 1.5.4 fixes
  CVE-2026-20337 and CVE-2026-20338, which affect only 1.5.0 to 1.5.3, plus
  CVE-2026-20339, CVE-2026-20345 to CVE-2026-20348 and CVE-2025-8088, which
  1.4.6 fixes too. https://github.com/Cisco-Talos/clamav/releases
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
  unmaintained one. Seafile 13's compose uses the untagged `redis` image, which
  already resolves to 8.x. This service's command starts with `sh`, so the image's
  entrypoint neither drops privileges nor loads the modules and Redis runs as root,
  as it did on 7.4; no compose change. Sources:
  https://github.com/redis/redis/releases/tag/8.0.0,
  https://github.com/redis/redis/releases/tag/8.10.3,
  https://github.com/redis/docker-library-redis/blob/release/8.10/alpine/docker-entrypoint.sh,
  https://manual.seafile.com/latest/setup/setup_ce_by_docker/
- Moved `redis` to `8.12.0-alpine` on 2026-11-30 (released 2026-11-22), a new minor of
  the same major. The release notes list new commands, more compact encodings and bug
  fixes, and no breaking change. Redis does not load data files written by a newer
  version, so a rollback needs the backup of the Redis data. 8.12.0 read an 8.10.3 data
  directory unchanged: several key types, a TTL, RDB and AOF. Source:
  https://github.com/redis/redis/releases/tag/8.12.0
- Moved to `13.0.30` on 2026-11-26 (released 2026-11-20), with SeaDoc `2.0.14`
  (2026-11-20). A security release, without an upgrade step or SQL change
  (changelog: https://plus.seafile.com/wiki/publish/seafile-wiki/5L80/, security list:
  https://plus.seafile.com/wiki/publish/seafile-wiki/O50D/; no CVE IDs given). High:
  the shared Markdown image endpoint could expose files outside the share. Medium:
  WOPI write and lock operations without an edit-permission check and PutFile
  without a lock check; **the OnlyOffice save callback without JWT validation**
  (this stack's `onlyoffice-callback.yml` opens that path with `access-public`, so
  13.0.30 is the release to run with it); share-link passwords leaking across users,
  a backslash in a file name bypassing the shared-folder quota, preview-only folder
  links allowing ZIP download, and four API checks. SeaDoc 2.0.13/2.0.14: SQL
  injection and path tampering fixed, download links hardened against SSRF,
  authentication and socket handling (high), and a rate limit of 600 requests per
  address and minute. The notification, metadata and thumbnail servers have no
  13.0.30 image; `13.0-latest` still resolves to the pinned 13.0.29/13.0.28. The
  upgrade on data is checked with the Community Edition image of the same release
  (`apps/seafile`): library and file there afterwards, the file downloads.
- **Seafile 14 is not a pin target yet.** Every 14.0 release so far (14.0.9 to
  14.0.11) is labelled beta in the changelog, and the manual's `latest` still points
  to 13.0. What the move will ask, from the 14.0 upgrade notes: new server
  compose files; `ENABLE_SEAFDAV`, `ENABLE_METADATA_MANAGEMENT` and the search
  settings move into `.env`; `METADATA_SERVER_URL` becomes
  `INNER_METADATA_SERVER_URL`; face recognition is removed; the AI settings move to
  `conf/seafile_ai_config.yaml`; several `seahub_settings.py` keys are removed or
  renamed (traffic limits per role); SeaDoc 3.0; for 14.0.11 a manual
  `md_server_snapshots` table. No downgrade path is documented. Revisit when a 14.0
  release is no longer marked beta.
- **MariaDB 10.11 stays.** It is the line Seafile 13 and 14 ship in their own compose
  files, and it is supported until 2028-02-16 (https://mariadb.org/about/#maintenance-policy).
  The pin moved to `10.11.20` on 2026-11-30 (released 2026-11-16, on Docker Hub since
  2026-11-28): 13 CVEs, highest CVSS 7.5. Seafile CE 13.0.30 was run with
  the same MariaDB and Redis tags on existing data; Pro itself was not. A
  move to 11.8 LTS is possible but neither named nor excluded by Seafile; it would
  be its own step with a dump, as `README.md` → *Backup* describes.
- ClamAV moved to `1.5.5` on 2026-11-26 (released 2026-11-18,
  https://github.com/Cisco-Talos/clamav/releases): ten CVEs in the scanner's parsers,
  CVE-2026-76411, -76414 to -76417, -76421, -76422, -76430, -76515 and -76516 —
  out-of-bounds writes in the LZX and UPX/PE unpackers among them, reached by any
  uploaded file the scanner reads. No configuration change. The image is amd64 only,
  as before.
- SeaSearch stays at `1.0.8`: `1.0.9` was pushed on 2026-11-24 without release notes,
  and `1.0-latest`, the tag Seafile's compose files name, still points to 1.0.8.
  Move when upstream promotes it.
- **`app-internal` is internal since 2026-11-26**, as in `apps/seafile`. It was a plain
  bridge because ClamAV and Seafile AI reach the internet over it; that gave the
  database, Redis, SeaSearch and the metadata server a way out as well, and
  disconnecting the edge network did not cut the stack off. ClamAV and Seafile AI
  now join a second network, `app-egress` (`<project>-egress`), that no other
  service joins. Checked: ClamAV 1.5.5 loads its signatures over `app-egress`,
  answers on `app-internal` and finds the EICAR test string sent from there; a
  container on `app-internal` alone resolves no outside name. **Upgrade:** the
  network's `internal` flag changes, so Compose recreates it — run
  `docker compose down` and `docker compose up -d` in a maintenance window rather than
  a bare `up -d` under a running stack.

## Upgrade checklist

When bumping the Seafile Pro version:

1. Check [Seafile changelog](https://manual.seafile.com/changelog/server-changelog/)
2. Check [upgrade notes](https://manual.seafile.com/13.0/upgrade/upgrade_docker/)
3. Bump `APP_TAG` and related service tags in `.env`
4. `docker compose pull` → `docker compose up -d`
5. Check `docker compose logs -f seafile-pro-app` for migration output
6. Verify login and file access
7. Re-run search index: `docker exec seafile-pro-app pro.py search --update`

## Troubleshooting & Verification

### Check all services are running

```bash
docker compose ps
# All containers should be Up/Healthy. No "Restarting" loops.
```

### Verify environment variables reach containers

```bash
# JWT key in Seahub's process — `docker exec … env` shows the configured
# environment only, never what secrets-env.sh exported (prints 1)
docker exec seafile-pro-app sh -c 'tr "\0" "\n" < /proc/$(pgrep -f "gunicorn.*seahub" | head -1)/environ | grep -c ^JWT_PRIVATE_KEY='

# No credential in any container's configuration (prints nothing)
docker inspect $(docker compose ps -q) --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -i "password=.\|_key=.\|secret=."

# SeaSearch admin credentials
docker exec seafile-pro-seasearch env | grep SS_FIRST
```

### Check service connectivity

```bash
# SeaSearch reachable from app?
docker exec seafile-pro-app curl -s http://seasearch:4080/version
# Expected: {"version":"v0.0.0",...}

# Notification server reachable from outside?
curl -s https://your-domain/notification/ping
# Expected: {"ret": "pong"}

# Thumbnail server reachable from app?
docker exec seafile-pro-app curl -sI http://seafile-pro-thumbnail/thumbnail/ping
# Expected: HTTP 405 (Method Not Allowed = server runs, just doesn't accept HEAD)

# ClamAV reachable from app?
docker exec seafile-pro-app bash -c "echo PING | nc -w3 clamav 3310"
# Expected: PONG

# Metadata server reachable from app?
docker exec seafile-pro-app curl -s http://md-server:8084/
```

### Check config files

```bash
# seahub_settings.py — OnlyOffice + Metadata + Thumbnail settings
docker exec seafile-pro-app grep -i "onlyoffice\|metadata\|thumbnail\|Blueprint" /shared/seafile/conf/seahub_settings.py

# seafevents.conf — SeaSearch config
docker exec seafile-pro-app cat /shared/seafile/conf/seafevents.conf | grep -A5 "SEASEARCH"

# seafile.conf — ClamAV config
docker exec seafile-pro-app cat /shared/seafile/conf/seafile.conf | grep -A7 "virus_scan"
```

### Check logs for errors

```bash
# Seafile app logs (main errors)
docker exec seafile-pro-app cat /shared/seafile/logs/seafevents.log | tail -30

# Specific error search
docker exec seafile-pro-app cat /shared/seafile/logs/seafevents.log | grep -i "error\|fail" | tail -10

# Virus scan status
docker exec seafile-pro-app cat /shared/seafile/logs/seafevents.log | grep -i "virus" | tail -10

# SeaSearch logs
docker exec seafile-pro-seasearch cat /opt/seasearch/data/log/seasearch.log | tail -20

# Individual service logs
docker compose logs --tail=20 seafile-pro-seadoc
docker compose logs --tail=20 seafile-pro-notification
docker compose logs --tail=20 md-server
docker compose logs --tail=20 seafile-pro-thumbnail
docker compose logs --tail=20 seasearch
```

### Test ClamAV virus detection

```bash
# EICAR test (harmless test signature)
docker exec seafile-pro-app bash -c "curl -s https://secure.eicar.org/eicar.com.txt | clamdscan -"
# Expected: stream: Eicar-Test-Signature FOUND
```

### Trigger manual search index

```bash
# Useful after first install or adding many files
docker exec seafile-pro-app /opt/seafile/seafile-server-latest/pro/pro.py search --update
```

### Check original entrypoint/CMD of an image

```bash
# Useful when adding new overlay services
docker inspect --format='{{json .Config.Entrypoint}} {{json .Config.Cmd}}' <image>
```

### Common issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| Service exit code 127 | Wrong entrypoint/command path | Check original CMD with `docker inspect` |
| "Waiting Nginx" loop | Missing Traefik labels + proxy-public | Add labels like CE reference |
| Thumbnail 403 | Router priority or missing JWT | Set priority=100, check env vars |
| Search "No results" | SeaSearch not configured in seafevents.conf | `docker compose restart seafile-pro-app` (auto-injects), or check manually with `grep SEASEARCH seafevents.conf` |
| A service fails to authenticate (database, Redis, JWT) | A file in `.secrets/` missing, empty or ending in a newline, or not listed under that service's `secrets:` | Check the file (`wc -c`), recreate the container (`up -d --force-recreate`) |
| ClamAV connection refused | Missing clamd-remote.conf mount | Mount config with TCPAddr clamav |
| OnlyOffice not loading | seahub_custom.py not injected | `docker compose restart seafile-pro-app` (auto-injects) |
| ClamAV not scanning | virus_scan not in seafile.conf | `docker compose restart seafile-pro-app` (auto-injects), or check manually with `grep virus_scan seafile.conf` |
| `access-vpn` rejects Tailscale-routed requests | A tailnet client connects over IPv6 and an IPv4-only `proxy-public` loses that source address before the allowlist is evaluated | Enable dual-stack — `TROUBLESHOOTING.md` §4.4 carries the daemon prerequisites and the overlay. `access-public` was the earlier workaround and removes the IP check for everyone |
| Redis `WARNING Memory overcommit must be enabled` in logs | Host sysctl not tuned | Add `vm.overcommit_memory = 1` to `/etc/sysctl.conf`, then `sysctl -p`; non-blocking until then |
| MariaDB `io_uring_queue_init() failed with EPERM` in logs | Kernel restricts io_uring (`io_uring_disabled=2`) | Non-blocking — MariaDB falls back to libaio automatically; no action needed |

## Upstream diff commands

```bash
# Compare upstream .env with ours
diff inbox/seafile-pro_original/.env apps/seafile-pro/.env.example

# Compare a specific service yml
diff inbox/seafile-pro_original/seafile-server.yml apps/seafile-pro/seafile-server.yml
```
