# Upstream Reference

## Source

- **Image:** https://github.com/paperless-ngx/paperless-ngx/pkgs/container/paperless-ngx
- **GitHub:** https://github.com/paperless-ngx/paperless-ngx
- **Docs:** https://docs.paperless-ngx.com/
- **Release notes:** https://github.com/paperless-ngx/paperless-ngx/releases
- **Config reference:** https://docs.paperless-ngx.com/configuration/
- **License:** MIT
- **Decision facts checked:** not yet
- **Origin:** Community · no single company · no single jurisdiction
- **Domain:** Documents and e-signature
- **Role:** Document management with OCR, tagging and full-text search
- **Last verified:** 2026-11-08 (3.4.2) — over IPv4, a new installation with Postgres 18.6 (the server major moved from 16) and Redis with cap_drop: a PDF uploaded through the API, consumed with OCR to PDF/A and found by full-text search, the original downloaded byte-identical after `down`/`up`, the refused client answered `403`; an existing Postgres 16 installation moves with the dump-and-restore path in the README (docs/labs/stack-refresh/2026-11-08-results.md)

## What we use

- Official `paperless-ngx` image, pinned tag
- `postgres:18` as primary backend (upstream also supports MariaDB + SQLite; Postgres is the recommended production path)
- `redis:8.12.0-alpine` for the Celery broker
- Official `gotenberg/gotenberg` image and `apache/tika` for document conversion + text extraction
- Native `_FILE` secret support (`PAPERLESS_DBPASS_FILE`, `PAPERLESS_SECRET_KEY_FILE`)

## What we changed and why

| Change | Reason |
|--------|--------|
| Five-service layout (app + db + redis + gotenberg + tika) | Upstream recommendation for the full feature set. Without Tika, email/Office file ingestion breaks; without Gotenberg, HTML → PDF breaks. |
| `_FILE` Docker Secrets for DB + SECRET_KEY | Natively supported; keeps credentials out of `.env` and `docker inspect` output |
| `SSO_CLIENT_SECRET` stays in `.env` (not a Docker Secret) | Paperless embeds it inside a JSON string env var (`PAPERLESS_SOCIALACCOUNT_PROVIDERS`); no `_FILE` support for values inside a larger JSON blob. Documented in README. |
| Custom Traefik middleware for `X-Forwarded-Proto` + `X-Forwarded-Host` | Paperless generates absolute URLs from these headers. Without them the UI links to `http://…` inside an `https://` page → Mixed Content errors. |
| Gotenberg flags `--chromium-disable-javascript` + `--chromium-allow-list=file:///tmp/.*` | Defence in depth — the conversion engine never runs JS and can only read from the temp dir we hand it. |
| `PAPERLESS_OCR_USER_ARGS` with `invalidate_digital_signatures` + `continue_on_soft_render_error` | Lets OCR proceed on signed PDFs and on minor render errors instead of failing the whole document |
| `app-internal` network with `internal: true` | DB/Redis/Gotenberg/Tika have no outbound routing |
| `no-new-privileges:true` on every service | Blueprint baseline |
| `USERMAP_UID` + `USERMAP_GID` instead of `user:` | Paperless uses s6-overlay which needs root for early init; it drops to the mapped UID internally |
| `APP_TRAEFIK_ACCESS=access-vpn` | Personal document store — VPN-only is the right default. Override to `access-public` consciously if publishing externally. |

## Version notes

- Apache Tika moved to `3.3.3.0` on 2026-10-31. Docker Hub
  carries the tag (pushed about 2026-10-21); the 3.3.2 and 3.3.3 change notes
  were not readable from the session that moved the pin — `CHANGES.txt` on
  Tika's main branch stops the 3.x line at 3.3.0, and tika.apache.org was not
  reachable — so breaking changes and advisories in the range are not checked;
  read https://tika.apache.org/ before a host run. The Java requirement of the
  3.x line is unchanged.
- Run at these tags on 2026-11-02; that run does not
  replace the change-note check above.
- Moved to `3.4.2` on 2026-11-05. No breaking
  change, renamed `PAPERLESS_*` variable or manual step is listed from 3.2.0 to
  3.4.2; Django migrations run on start as before. 3.3.2 fixes
  GHSA-c8f3-pqr2-rr24 (cross-user information disclosure in AI classification
  workflows on ownerless documents); 3.3.4 updates Pillow, aiohttp and the CA
  bundle for the eMudhra / emSign certificate incident.
- Gotenberg moved to `8.39` on 2026-11-05
  (upstream Paperless ships 8.38 at this time). Behaviour changes in the range:
  8.30 ships a smaller font set (Noto, DejaVu, Liberation, Carlito, Caladea);
  8.31 blocked private addresses by default and 8.32 reverted that; 8.37 warns
  at start about unanchored allow-list patterns, so `--chromium-allow-list` is
  now anchored (`^file:///tmp/.*`) in both compose files, as upstream Paperless
  did; 8.38 gives every Chromium conversion its own browser context and counts
  the raw request body against `--api-body-limit`; 8.39 rejects non-HTTP
  schemes on the URL routes, which Paperless does not call. Security fixes in
  the range include the ExifTool arbitrary file write (8.29), SSRF and DNS
  rebinding hardening (8.31–8.32), Chromium CVE-2026-87654 (8.38.1), and the
  ExifTool `j` alias, the `devtools://` scheme and the eMudhra roots (8.39).
- Gotenberg moved to `8.40.0` on 2026-11-05 (released the same day). Upstream calls it the final Gotenberg 8 release; the next
  is Gotenberg 9. It updates Chromium to 156.0.8078.79, which removes the two
  critical Chromium findings of 8.39 (CVE-2026-118333, CVE-2026-118337): 2
  critical image findings before, 0 after. Security fixes: QPDF encryption
  passwords can no longer inject options, the `*_DENY_PRIVATE_IPS` checks refuse
  every special-purpose range, Chromium distrusts the eMudhra roots from the
  first request. Behaviour changes concern `--chromium-host-resolver-rules`,
  `--chromium-proxy-server` and the `linux/386` image, none of which this stack
  uses; no compose change
  (https://github.com/gotenberg/gotenberg/releases/tag/v8.40.0).
- Moved `postgres` from `16.14` to `18.6` on 2026-11-05. PostgreSQL 18 support: upstream's own compose file ships
  `postgres:18`
  (https://github.com/paperless-ngx/paperless-ngx/blob/main/docker/compose/docker-compose.postgres.yml);
  the docs name no version range. The borgmatic entry in the README now names
  the 18 client. The 18 image keeps its cluster under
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
  unmaintained one. No Redis version requirement was found for Paperless-ngx. The
  image's entrypoint now drops to the `redis` user only when SETUID and SETGID are
  in the capability bounding set, empties that set while dropping, and fixes
  ownership only of `*.rdb` files and `appendonlydir` in `/data`. This service
  starts as root with Docker's default capabilities, so it drops to UID 999 as
  before; no compose change. Sources:
  https://github.com/redis/redis/releases/tag/8.0.0,
  https://github.com/redis/redis/releases/tag/8.10.3,
  https://github.com/redis/docker-library-redis/blob/release/8.10/alpine/docker-entrypoint.sh
- Moved `redis` to `8.12.0-alpine` on 2026-11-30 (released 2026-11-22), a new minor of
  the same major. The release notes list new commands, more compact encodings and bug
  fixes, and no breaking change. Redis does not load data files written by a newer
  version, so a rollback needs the backup of the Redis data. 8.12.0 read an 8.10.3 data
  directory unchanged: several key types, a TTL, RDB and AOF. Source:
  https://github.com/redis/redis/releases/tag/8.12.0
- Moved to `3.5.1` on 2026-11-26 (3.5.0 released 2026-11-17, 3.5.1 2026-11-18;
  https://github.com/paperless-ngx/paperless-ngx/releases). **Breaking: allowed hosts.**
  With `PAPERLESS_URL` set — this stack sets it to `https://${APP_TRAEFIK_HOST}` —
  3.5 admits only that host and `localhost`; before, any host was admitted. A
  request by IP address or by another name is answered 400. The healthcheck asked
  for `http://127.0.0.1:8000/` and turned the container unhealthy under 3.5.1; it now
  sends `Host: localhost`. Requests through Traefik carry the configured name and
  are unaffected. A deployment reached under a second name lists it in
  `PAPERLESS_ALLOWED_HOSTS`. Migrations `documents.0028` to `0030` replace the tag
  tree (django-treenode → adjacency list) and run at start; on data from 3.4.2 the
  documents, their text and the tags were there afterwards, and a new upload was
  consumed. New: `PAPERLESS_SESSION_CLEANUP_TASK_CRON` (default `0 3 * * *`) prunes
  expired sessions; bulk edits run asynchronously. No advisory in 3.5.x.
- Apache Tika moved to `3.4.0.0` on 2026-11-26 (Tika 3.4.0, 2026-11-20; the fourth
  number is the image build; change notes:
  https://github.com/apache/tika/blob/3.4.0/CHANGES.txt). It fixes CVE-2026-49875
  (Apache CXF, CRITICAL), which `3.3.3.1` carries; Paperless's own compose still
  ships 3.3.1.0. What changes for Paperless, which sends every Office file as
  multipart to `/tika/form/text` and a mail's HTML body as a plain PUT to `/tika`:
  - **Attachment cap.** A multipart upload over 50 MiB is refused with 413
    (`maxAttachmentBytes`, CVE-2026-54225). The 3.3.3 notes announce the cap as
    well, but `3.3.3.1` took a 55 MiB file. Through Paperless with 3.4: a 49 MiB
    docx is consumed, a 55 MiB docx fails with "Could not parse … with tika
    server", a mail with a 55 MiB attachment is consumed (the attachment never
    reaches Tika). `TIKA_MAX_ATTACHMENT_BYTES` (default 52428800, `-1` removes
    it) sets the cap through a server config the compose file writes; with
    200 MiB a 150 MiB docx passed inside the 1G memory limit. Compose does not
    recreate Tika when only the value changes: `docker compose up -d
    --force-recreate tika`.
  - **Embedding depth** on `/tika/form/text` rises from 9 to 20 levels: a docx
    nested 25 deep gave text from 10 levels under 3.3.3.1 and from 21 under 3.4.
  - **Zip-bomb ratio** rises from 100 to 1000, measured across the whole
    document.
  - Tika's server needs Java 17; the image brings it.
  Small docx, xlsx and a mail were consumed as before.
- Gotenberg stays at `8.40.0`, the last release of 8: Gotenberg 9 (2026-11-05)
  renames the PDF routes and fields Paperless calls, and Paperless does not support
  it (paperless-ngx issue 14839, closed as not planned for now). Three Gotenberg
  advisories of 2026-11-22 cover 8.40.0, and 8 gets no fix for them:
  - GHSA-2m5g-g83x-jqp7 (high) is a denial of service through the Markdown routes.
    Paperless 3.5.1 calls only HTML to PDF, LibreOffice and merge.
  - GHSA-vx35-gjgc-xcch (medium) concerns Windows drive-relative file names in ZIP
    responses; this container runs on Linux.
  - GHSA-f47w-2mr6-4rwm (low) lets LibreOffice's HTTPS requests skip the path
    deny-list. Gotenberg is only on `app-internal`, which has no outbound route.

## Upgrade checklist

Paperless does schema migrations on every minor bump. The classifier model may also need rebuilding.

### From 2.x to 3.x

3.x upgrades only from 2.20.15
(https://github.com/paperless-ngx/paperless-ngx/blob/v3.4.2/docs/migration-v3.md). An installation
on an older 2.x moves to `2.20.15` first, starts once so its migrations run, and then moves to 3.x.
What the move asks of this stack:

- **Database engine:** `PAPERLESS_DBENGINE: postgresql` is set in both compose files. 3.x documents
  it as required for PostgreSQL; 3.4.2 still infers it from `PAPERLESS_DBHOST`.
- **Secret key:** 3.x refuses to start without `PAPERLESS_SECRET_KEY`. This stack reads it from
  `.secrets/secret_key.txt`; keep the value, or sessions and signed tokens end.
- **Archive files:** `PAPERLESS_ARCHIVE_FILE_GENERATION` defaults to `auto`, so a born-digital PDF
  that already has text gets no PDF/A copy. 2.x made one for every document; set `always` to keep
  that. `PAPERLESS_OCR_MODE=skip` is now `auto`.
- **Removed settings:** `PAPERLESS_OCR_SKIP_ARCHIVE_FILE`, `PAPERLESS_CONSUMER_BARCODE_SCANNER`,
  `PAPERLESS_CONSUMER_POLLING_DELAY` and `PAPERLESS_CONSUMER_POLLING_RETRY_COUNT` are gone;
  `PAPERLESS_CONSUMER_POLLING` is `PAPERLESS_CONSUMER_POLLING_INTERVAL`, and
  `PAPERLESS_CONSUMER_IGNORE_PATTERNS` takes regular expressions. The SSL, timeout and pool
  variables move into `PAPERLESS_DB_OPTIONS`. Remove them from `.env` and the compose override.
- **Duplicates** are consumed and marked in the UI; `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true`
  refuses them as 2.x did.
- **Encrypted documents** must be decrypted with `decrypt_documents` on 2.x; 3.x cannot read them.
- **Consume scripts** receive no positional arguments; they read `DOCUMENT_ID`,
  `DOCUMENT_SOURCE_PATH` and the other environment variables.
- **Search** moves to Tantivy; the index is rebuilt on the first start. Saved views that searched
  notes or custom fields without a prefix need `notes.note:` or `custom_fields.value:`.
- **OIDC** (`sso.yml`): a callback that fails with `invalid_client` needs `"token_auth_method"` in
  the provider's `settings`.
- **Task history** is dropped by the migration.
- **CPU:** the classifier needs `x86-64-v2` (SSE4.2); on an older CPU set
  `PAPERLESS_TRAIN_TASK_CRON=disable`.

### Every update

1. Release notes: https://github.com/paperless-ngx/paperless-ngx/releases (look for "Breaking changes")
2. Back up:

   ```bash
   # Use Paperless's own exporter — it knows what to include
   docker compose exec paperless-app \
     document_exporter /usr/src/paperless/export --compare-checksums --use-filename-format
   tar czf paperless-export-$(date +%Y%m%d).tgz volumes/export volumes/media
   # Plus raw Postgres dump
   docker compose exec db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' \
     > paperless-db-$(date +%Y%m%d).sql
   ```

3. Bump `APP_TAG` in `.env`
4. `docker compose pull && docker compose up -d`
5. Watch migrations:

   ```bash
   docker compose logs paperless-app --follow
   ```

   Expect `Applying migrations...` and `Listening at: http://:::8000`.
6. Verify:
   - UI loads, document list populated
   - Drop a test PDF in `./volumes/consume/` — it should be consumed within seconds
   - `docker compose exec paperless-app /command/with-contenv python3 manage.py check` returns no errors

### Rollback

Paperless's Django migrations are forward-only. Rollback = restore the SQL dump + media volume and revert `APP_TAG`.

## Related images to keep in sync

- `postgres:18` — safe to update within 18.x
- `redis:8.12.0-alpine` — safe to update within 8.x
- `gotenberg/gotenberg` — independent; follow its release cadence. Bump conservatively; new majors can change HTTP APIs that Paperless calls.
- `apache/tika` — pinned in `.env.example` (`TIKA_TAG`); review its change notes before the next bump.

## Useful commands

The service is `paperless-app`. `python manage.py` under `exec` does not see the
secrets the container read at start and stops on `PAPERLESS_SECRET_KEY`; the
image's wrappers (`createsuperuser`, `document_*`) and `/command/with-contenv`
carry them.

```bash
# Shell
docker compose exec paperless-app bash

# Django shell (inspect models)
docker compose exec -u paperless paperless-app /command/with-contenv python3 manage.py shell

# Run a specific management command
docker compose exec -u paperless paperless-app /command/with-contenv python3 manage.py <command>

# Common management tasks
docker compose exec paperless-app createsuperuser
docker compose exec paperless-app document_thumbnails      # regenerate thumbnails
docker compose exec paperless-app document_index reindex   # rebuild search index
docker compose exec paperless-app document_retagger        # rerun tag matching
docker compose exec paperless-app document_sanity_checker  # originals, archives, checksums

# Full export — mail passwords and other sensitive fields in plain text unless --passphrase
docker compose exec paperless-app \
  document_exporter /usr/src/paperless/export --compare-checksums --use-filename-format

# Restore from an export
docker compose exec paperless-app \
  document_importer /usr/src/paperless/export

# Raw DB dump
docker compose exec db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > dump.sql
```
