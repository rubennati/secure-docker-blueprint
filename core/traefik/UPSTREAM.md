# Upstream Reference

## Source

- **Traefik image:** https://hub.docker.com/_/traefik
- **Traefik docs:** https://doc.traefik.io/traefik/
- **Traefik GitHub:** https://github.com/traefik/traefik
- **Socket proxy image:** https://hub.docker.com/r/tecnativa/docker-socket-proxy
- **Socket proxy GitHub:** https://github.com/Tecnativa/docker-socket-proxy
- **CrowdSec bouncer plugin:** https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin
- **License:** MIT
- **Edition gating:** Traefik Proxy is complete as ingress controller, reverse proxy and load balancer. A native web application firewall, the LDAP, JWT, OAuth and OIDC authentication middleware, HashiCorp Vault integration, distributed rate limiting, HTTP caching and multi-cluster management belong to Traefik Hub, a separate commercial product — https://traefik.io/pricing/ · checked 2026-09-21
- **Commercial model:** free self-hosted; Traefik Hub is sold as a separate product built on it — https://traefik.io/pricing/ · checked 2026-09-21
- **Decision facts checked:** 2026-09-21
- **Origin:** France · Traefik Labs · EU
- **Domain:** Infrastructure
- **Role:** Reverse proxy: TLS, access policies and security headers in front of every other service
- **Last verified:** 2026-11-01 (v3.7.17, socket-proxy v0.5.0) — dual-stack `direct` profile: ACME DNS-01 wildcard, the published ports per family with the IPv6 DNAT on `proxy-public`, the access policies from outside over IPv4 and IPv6, edge networks moved and back, the v0.9.5 `.env` migrated and rolled back in both shapes, the CrowdSec bouncer and AppSec at the entrypoint (docs/labs/ingress/2026-11-01-results.md). The pin names this release since 2026-11-02
- **Support window:** upstream policy since 3.6 is six months of support from a minor's GA date, with the last minor of a major supported for two years after the next major — https://doc.traefik.io/traefik/deprecation/releases/. 3.7 went GA 2026-05-05; 3.8 went GA 2026-11-23 and is the current line. **3.6 left security support on 2026-08-16** and 2.11 on 2026-09-07; neither is a pin target. Check this date before the next bump, not the version number alone.

## What we use

- Official `traefik` image, major version `v3.x`
- `tecnativa/docker-socket-proxy` as HAProxy-based Docker API filter — Traefik never touches `/var/run/docker.sock` directly
- Templated configuration: `.tmpl` files under `ops/templates/` are rendered via `envsubst` into `config/` by `ops/scripts/render.sh`
- File provider for all dynamic routing (middlewares, TLS profiles, access policies, system router) — Docker labels are used only by apps advertising their own routes
- Static config in `ops/templates/traefik.yml.tmpl`; dynamic config split into purpose-specific files under `ops/templates/dynamic/`

## What we changed and why

| Change | Reason |
|--------|--------|
| Two-container deployment (Traefik + socket-proxy) | Hardens the Docker API surface — Traefik only ever sees the filtered endpoints (`CONTAINERS`, `NETWORKS`, `INFO`, `EVENTS`, `PING`, `VERSION`) the socket-proxy allows. Start/stop/exec are denied by default. |
| `read_only: true` + `tmpfs: /tmp` on Traefik | Entire filesystem is immutable; only `/tmp` is writable, only in memory. Stops a compromise from persisting anywhere except the mounted ACME + log volumes. |
| `read_only: true` + `tmpfs: /run, /tmp` on socket-proxy | Same reasoning — HAProxy doesn't need a writable root. |
| `socket_proxy_net` is `internal: true` | Only Traefik can reach the proxy; nothing from `proxy-public` can pivot onto the Docker API. |
| Envsubst template pipeline (`ops/scripts/render.sh`) | Traefik's dynamic provider does not substitute `${VARS}` inside YAML. Rendering templates externally keeps `.env` as the single source of truth and avoids hand-maintained config drift. |
| `ops/scripts/validate.sh` | Pre-flight: `.env` well-formed and its required values present and valid (bindings, `TRUSTED_RANGES`, `EDGE_NETWORKS`, durations), the rendered files in step with `.env`, a warning on an empty `CF_DNS_API_TOKEN`; `--strict` after `up -d` checks the published addresses. |
| Access policies as five named middlewares (`access-public` / `access-trusted` / `access-vpn` / `access-trusted-vpn` / `access-blocked`), position 1 of the model | Lets every router pick its exposure separately from its security posture — two orthogonal axes instead of one entangled list. |
| Rate limit and headers as two separate positions (`limit-*`, `headers-*`) with per-app blocks, in one `model.yml` | One value per function instead of a chain that bundled three; what an application needs is named, not inferred from a level. Documented in `README.md` and `docs/standards/traefik-security.md`. |
| No Traefik labels on the Traefik container itself | The dashboard router lives in `config/dynamic/routers-system.yml` (file provider) so the Traefik container stays configuration-free beyond static flags. |
| CrowdSec bouncer plugin in static config, middleware in dynamic config | Static plugin registration requires a restart; the routing middleware is hot-reloaded. Splitting them keeps day-to-day changes zero-downtime. |
| `CROWDSEC_BOUNCER_ENABLED` in `.env` renders both halves of the integration — the plugin block between the `crowdsec-bouncer` markers in `traefik.yml.tmpl` and the middleware file `dynamic/crowdsec.yml.tmpl` | The previous flow had the operator uncomment blocks in two tracked templates. A checkout restored the comments, and the next render silently dropped the plugin and the middlewares while the container kept running with both — a host was found in exactly that state on 2026-09-13. With the switch, the rendered state is a function of `.env`, `render.sh` refuses to render over an enabled `config/` that `.env` does not declare, and the CI gate renders both switch states instead of grepping templates. |
| `TLS_DEFAULT_OPTION` builds Traefik's reserved `default` option from one of three profiles (`tls-compatible`, `tls-standard`, `tls-strict`) | Every `tls=true` router takes `default` (an entrypoint-level option reaches none of them, measured); a router names its own profile only as a documented exception. |
| Host-exposed ports explicit (`TRAEFIK_HTTP_PORT`, `TRAEFIK_HTTPS_PORT`) | Allows binding Traefik to non-privileged ports when running behind another LB or on a port-forwarded VPS. |
| Dual-stack `proxy-public` as a Compose overlay (`network-dual-stack.yml`) rather than baked into `docker-compose.yml`; the published ports rendered per family into `config/published-ports.yml` | Docker cannot mix "IPv6 subnet present" with "IPv6 disabled" in one static network block, and an unconditional IPv6 default in the base file would risk existing deployments whose `proxy-public` was auto-assigned an IPv4 subnet. The overlay pattern (same mechanism as `apps/paperless-ngx/sso.yml`) keeps that choice in `COMPOSE_FILE`: `.env.example` applies it for a new installation ([DEC-063](../../.ai/decisions.md#dec-063), [DEC-075](../../.ai/decisions.md#dec-075)), an existing one keeps the list it has. A fixed port line cannot be left out when its variable is empty, so `render.sh` writes only the families whose bind variable holds an address. See `docs/ipv6-dual-stack.md`. |
| `render.sh` places every output by rename (temporary file + `mv`) | Traefik re-reads `config/dynamic/` on any change; a truncate-then-fill write can be read as an empty file, which drops every middleware that file defines and disables every router naming one for a reload cycle. Seen on a host on 2026-09-14 (18 routers, one cycle). A rename is atomic, so the watcher only sees complete files. |
| Logrotate: one stanza per log, `copytruncate` for `traefik.log` | Traefik 3 reopens only the access log on `USR1`; the main log descriptor stays on the renamed file, the visible `traefik.log` stays empty, and the next rotation compresses what Traefik is writing to. Measured on v3.7.13, 2026-09-14. The main log is opened `O_APPEND`, so truncating in place is safe. |
| `forwardedHeaders.trustedIPs` rendered from `ops/cloudflare-ips.txt` | Without a trusted-sender list, Traefik cannot distinguish a client address forwarded by Cloudflare from one a client writes into its own request headers — `docs/security-verification.md` (control #12). The ranges live in one file rather than in the template so that a script can compare them with Cloudflare's published lists (`scripts/ci/check-cloudflare-ips.py`, weekly in `cloudflare-ips.yml`); `render.sh` builds the YAML list from the file, which `envsubst` alone could not. |
| Entrypoint timeouts from `.env` (`TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT`, `TRAEFIK_IDLE_TIMEOUT`) | Traefik 3.7 defaults to 60 s read, no write timeout and 180 s idle, and the template used to set none, so a held connection was unbounded on the write side. The variables ship at those defaults — behaviour unchanged — and a value is set only after the longest legitimate response has been read from the access log, because a write timeout ends a large download at that point. |

## Version / tag notes

- **Moved to `v3.8.0` on 2026-11-26** (released 2026-11-23, the first release of
  the 3.8 line; https://github.com/traefik/traefik/releases/tag/v3.8.0,
  https://doc.traefik.io/traefik/v3.8/migrate/v3/). It carries the same three
  advisories as v3.7.20 below, so the move adds no security fix — it moves the
  installation onto the line upstream now supports. The migration notes of 3.8.0
  are Kubernetes and Gateway API apart from four points: BasicAuth's 1024-byte
  password limit and the dot-segment resolution with path parameters (both already
  in 3.7.18, see the checklist table), `**.example.com` in `Host`/`HostSNI` (ACME
  issues no certificate for it; no rule here uses it) and `peerCertURI` deprecated
  for `peerCertSANs` (not set here). Nothing listed for the Docker provider,
  headers, `ipAllowList`, `rateLimit`, `compress` or the static configuration; no
  data migration. New and opt-in: ACME `reusePrivateKey`, per-router
  `respondingTimeouts`, buffering switches, a tap middleware. Measured with the
  rendered configuration of this tree, before and after: the same log lines at
  start (the alias-headers and encoded-characters warnings), the same answers —
  200 through `access-public`, 403 on the dashboard under `access-vpn`, 404 for an
  unknown host, 301 on port 80 — the same security headers, Brotli still
  negotiated, `/foo/..;x/` still resolved; plugin v1.7.1 loads and reads its key
  from the secret.
- **Moved to `v3.7.20` on 2026-11-26** (released 2026-11-23). Three advisories:
  - GHSA-3rh5-223h-cpwr (high): the Brotli writer of the Compress middleware held megabytes
    of state per response in flight, unbounded, and any client selects Brotli with
    `Accept-Encoding: br` — the Brotli counterpart of GHSA-x5pf-cqh3-2gv8.
    `compress@file` sits on the `websecure` entrypoint in front of every router, so it
    reaches every installation. v3.7.20 bounds that memory; `br`, `zstd` and `gzip` are
    still negotiated as before (measured; the memory bound itself was not load-tested).
  - GHSA-42x2-976f-ph52 (medium): the Docker and Swarm provider `password`, the Knative
    `token` and the HTTP provider `headers` were not redacted from DEBUG logs, support
    dumps and usage statistics. Does not reach this blueprint: the Docker provider talks to
    the socket proxy without a password, and neither Knative nor the HTTP provider is used.
  - GHSA-9657-c2gv-wjpj (medium): a router whose rule spells a host with a trailing dot
    escaped the TLS-option conflict detection and could serve a host protected by
    client-certificate options. Does not reach this blueprint: no TLS option here asks for
    client certificates, and the routers come from one operator.
  The rendered configuration loads under 3.7.20 with the same log lines as under 3.7.19,
  and the path-parameter probe of 3.7.19 gives the same answers. v3.8.0 was released the
  same day; the pin stays on the 3.7 line for this patch release.
  Sources: https://github.com/traefik/traefik/releases/tag/v3.7.20,
  https://github.com/traefik/traefik/security/advisories/GHSA-3rh5-223h-cpwr
- **Moved to `v3.7.19` on 2026-11-23.** v3.7.18 (2026-11-10) fixes five advisories, four of
  which reach this blueprint:
  - GHSA-cp28-5662-543f (high): `sanitizePath` left a dot-segment carrying a path parameter
    (`/..;x/`) unresolved, so Traefik routed and applied middlewares on one path and the
    backend could resolve another. The shape exists here wherever a path router opens part
    of a host whose main router is closed — `apps/onlyoffice/file-host-paths.yml`, the
    Seafile OnlyOffice callback, Collabora's `/cool/convert-to`: under 3.7.17,
    `/cache/files/..;x/admin` matched the `access-public` router and reached the backend
    unchanged; under 3.7.19 it is resolved to `/admin` before routing and the closed main
    router answers 403. A backend that strips path parameters (servlet containers) turned
    that into a bypass; which of the backends here do was not tested — the release closes
    it at Traefik for all of them. A `;` inside a name (`a;b.txt`), `..` inside a name
    (`x..y`, `..file;v=1`), an encoded `%3B` and OnlyOffice's `/<version>-<hash>/web-apps/`
    paths reach the backend unchanged. Only a segment that is exactly `..`, `.` or empty
    before its `;` is now resolved (`/foo/;bar/baz` → `/foo/baz`).
  - GHSA-x5pf-cqh3-2gv8 (high): the Compress middleware held about 18 MiB of zstd encoder
    state per open response, an unauthenticated memory exhaustion. `compress@file` sits on
    the `websecure` entrypoint, in front of every router.
  - GHSA-p956-6gvv-mxqp (high): ForwardAuth NTLM bypass through `Proxy-Authorization`, an
    incomplete fix of GHSA-hrpp-p4fc-wwf8. Reaches deployments with
    `AUTHENTIK_FORWARD_AUTH_ENABLED=true` (`authentik.yml.tmpl`).
  - GHSA-rr42-h8r2-f28g (medium): BasicAuth hashed passwords of any length with MD5-crypt,
    about 1857 times the CPU per request, before authentication. Reaches the stacks with a
    `basicAuth` middleware of their own (homepage, dashy, heimdall, ollama, paperless-gpt,
    scrutiny). Passwords longer than 1024 bytes are now refused with 401.
  - GHSA-ccgh-9g52-6vwg (high) is in the ingress-nginx provider, which this blueprint does
    not use.
  v3.7.19 (2026-11-13) only bumps quic-go, klauspost/compress and x/crypto. The rendered
  configuration (model, TLS profiles, system routers, redirects) loads under 3.7.19 with the
  same log lines as under 3.7.17: the `aliasHeadersStrategy` warning per entrypoint and the
  encoded-characters notice, nothing else. The CrowdSec plugin was not loaded in that run.
  Sources: https://github.com/traefik/traefik/releases/tag/v3.7.18,
  https://github.com/traefik/traefik/releases/tag/v3.7.19,
  https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3718
- **Pinned to the exact release `v3.7.17` since 2026-11-02**, the release verified on a host. Until then the pin was the 3.7 minor line, `traefik:v3.7`, which
  can resolve to a newer patch with no change in this repository — the drift
  `docs/standards/status-model.md` does not count as verified. A patch release is now
  a bump like any other, with the checklist below.
- `traefik:v3.7` was pinned to the 3.7 minor line, which then resolved to `3.7.13`. It was
  moved off `v3.6` on 2026-09-13 because 3.6 had left security support on 2026-08-16
  and six advisories published 2026-09-07 and 2026-09-10 have no fix on any 3.6
  release: CVE-2026-88007 (critical, HTTP/3 backend NTLM connection reuse),
  CVE-2026-88008 (high, request smuggling), CVE-2026-88004 (high, entrypoint
  header-name sanitization bypassed via request trailers), CVE-2026-88009 (high,
  rootless HTTP/1 request target routes as `/` but is forwarded verbatim, bypassing
  path-scoped routing and middleware), CVE-2026-88011 and CVE-2026-88012. All are
  patched in 3.7.12 or 3.7.13. The full finding is in
  [`../../docs/audits/dependency-sweep-2026-09-13.md`](../../docs/audits/dependency-sweep-2026-09-13.md).
- **Moved on a host on 2026-09-13**, from 3.6.10 straight to 3.7.13 with the rendered
  configuration untouched. The bouncer plugin at `v1.4.5` — the version that host had
  rendered, older than the `v1.7.1` this template names — loaded under 3.7.13 without
  change, so the plugin/interpreter boundary held across the minor. A throwaway
  `traefik:v3.7` container run against a copy of the live configuration with the ACME
  resolvers and the Docker provider removed answered that question before the live
  container was touched; it is a cheap preflight and it is what the checklist below
  now asks for.
- **The CrowdSec integration is switched in `.env`, not in the templates.**
  `CROWDSEC_BOUNCER_ENABLED=true` makes `render.sh` emit the plugin block and
  `config/dynamic/crowdsec.yml`; `false` removes both. A host that enabled the
  integration the old way — by uncommenting tracked templates — is refused by
  `render.sh` until `.env` declares the switch, because rendering over that state
  would drop the plugin and the middlewares while the container keeps running with
  both. The migration is in the README under "Migrating an installation that
  enabled the integration before the switch" and ran on a host on 2026-09-14: dry run
  into a copy, semantically identical to the live `config/`, then the live render —
  no restart, the routers carrying `crowdsec-basic` unchanged, the bouncer still
  polling.
- Traefik v2 → v3 was a breaking upgrade; **do not** jump majors without reading the migration guide: https://doc.traefik.io/traefik/migration/v2-to-v3/
- **`tlsResolver` (TLS-ALPN-01) was exercised on a live host on 2026-09-15**, restart and
  all: `apps/whoami`'s router set to it, `docker compose up -d` on `whoami`, then Traefik
  force-recreated to load the resolver into the running process. The mechanism is sound —
  Traefik started with no error against the resolver itself, `whoami@docker`'s router
  carried `certificateResolver: tlsResolver` with no complaint, every other route answered
  identically before and after, and the bouncer kept polling. **No certificate was actually
  requested.** This host runs wildcard mode (`ACME_WILDCARD_DOMAIN=example.com`), and
  `whoami.example.com` is already covered by the stored wildcard certificate — Traefik
  matches an incoming SNI against every certificate in its store regardless of which
  resolver owns it, finds the wildcard already satisfies `whoami.example.com`, and never
  proceeds to ask `tlsResolver`'s ACME provider for a new one. `acme.json` confirms it:
  two minutes after the restart, `tlsResolver`'s bucket was still empty. **A resolver
  cannot be proven to actually issue on a wildcard-mode host** for any hostname the
  wildcard already covers — only for one it does not, which on this host meant no
  hostname could be tested without either using a domain outside `*.example.com` or
  disabling wildcard coverage, neither of which this verification did. The change was
  reverted afterward: `whoami` back to `cloudflare-dns`, template unaffected.
- `tecnativa/docker-socket-proxy:3.4` is pinned by digest (`sha256:027f9fa5ee70be5836eeaa10ce889d7a83f34a8db16a7f412818b92997e0beab`), moved from `v0.5.0` on 2026-11-30. Upstream deprecated its version tags on 2026-11-16 and keeps `lts`, `latest` and `3.4`, which is the HAProxy line (https://github.com/Tecnativa/docker-socket-proxy/discussions/197). Those tags are rebuilt, so the digest fixes the build, and a refresh means a new digest. HAProxy goes from 3.4.2 to 3.4.7. The template inside the image is unchanged, and this stack mounts its own. With the compose file's settings the proxy was healthy and answered 200 only for `_ping`, `version`, `info`, `containers`, `networks` and `events`; every other path tested and every write got 403. With the settings of Dockhand, Obot and Beszel, both versions gave the same answers.
- The previous move, `v0.4.2` to `v0.5.0`, was on 2026-09-13. Minor releases change the set of default-enabled endpoints — re-confirm `CONTAINERS`/`NETWORKS`/`ALLOW_*` flags after each bump. v0.5.0 updates the HAProxy base and adds `ALLOW_PAUSE` / `ALLOW_UNPAUSE`, both in upstream's revoked-by-default group, so the permitted surface is unchanged.
- CrowdSec bouncer plugin version comes from `CROWDSEC_BOUNCER_PLUGIN_VERSION` in `.env`; `.env.example` ships `v1.8.2`, and `render.sh` falls back to that when the variable is absent. Releases: https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin/releases
  - The options this blueprint uses — `crowdsecMode`, `crowdsecLapiScheme`, `crowdsecLapiHost`, `crowdsecLapiKey`, `updateIntervalSeconds`, `crowdsecAppsecEnabled`, `crowdsecAppsecHost`, `crowdsecAppsecFailureBlock`, `crowdsecAppsecUnreachableBlock` — are unchanged from `v1.4.5` through `v1.7.1`. The only deprecations in that range are `BanHTMLFilePath` → `BanFilePath` and `CaptchaHTMLFilePath` → `CaptchaFilePath` (v1.7.0), neither of which this blueprint sets.
  - Moved to `v1.8.2` on 2026-11-30. Two changes matter here:
    - With `forwardedHeadersTrustedIPs` set, the plugin reads the client header only from a listed sender (security fix, https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin/pull/415). This blueprint was not exposed: it uses `X-Forwarded-For`, which Traefik deletes from any other sender.
    - `crowdsecAppsecFailureBlock` now decides for every unexpected AppSec status, a `401` for a rejected key included (pull request 435). It is `false` here. With a rejected key, v1.8.2 let every request pass, a `/.env` probe included, and logged `statusCode:401`; v1.7.1 answered 403 to both. Bans already loaded stayed in force. An AppSec ban now uses the status AppSec returns (pull request 436).
  - Checked in a lab with Traefik v3.8.0 and CrowdSec v1.8.2: the plugin loads, a banned address gets 403 and AppSec blocks `/.env`. In `none`, a forged `X-Forwarded-For` neither lifted a ban nor banned another client, and a forged `CF-Connecting-IP` lifted no ban. In `cloudflare`, with a lab address added to the trusted ranges, the client that sender appended decided, and a forged header from any other sender changed nothing. Real Cloudflare traffic was not part of it.
  - Verified against the upstream release notes only for `v1.7.1`. `v1.4.5` is the release that has run: a host carried it through Traefik 3.6.10 and then 3.7.13 (2026-09-13), and it loaded under both. Pin a newer tag only after verifying it compiles against the running Traefik version — the preflight in the upgrade checklist answers that without touching the live container. Traefik fetches and interprets the plugin at startup, so a bump takes effect on restart, not on reload.

## Upgrade checklist

### Minor bump within v3

A minor bump inside v3 still changes request handling. Read the per-version migration
notes, not only the release notes — https://doc.traefik.io/traefik/migrate/v3/ carries a
section per patch release. Between 3.6 and 3.8.0 these apply to this blueprint:

| Version | Change | What it touches here |
|---|---|---|
| 3.8.0 | `**.example.com` matches nested subdomains in `Host`/`HostSNI`; ACME refuses such names | no rule here uses `**` |
| 3.8.0 | `peerCertURI` on a ServersTransport deprecated for `peerCertSANs` | not set in `servers-transports.yml` |
| 3.7.18 | a `..`, `.` or empty segment with path parameters is resolved like a plain dot-segment (`/foo/..;x/bar` → `/bar`) | routing now sees the path the backend resolves; legitimate paths with `;` or `..` inside a name are unchanged (measured 2026-11-23) |
| 3.7.18 | BasicAuth refuses passwords longer than 1024 bytes with 401, not configurable | stacks with their own `basicAuth` middleware |
| 3.7.13 | `Upgrade: h2c` and `HTTP2-Settings` are no longer forwarded; use the `h2c://` scheme | any backend negotiating cleartext HTTP/2 |
| 3.7.13 | rootless request targets rejected with 400 (RFC 9112) | clients sending non-conforming targets |
| 3.7.12 | `underscoreHeadersStrategy` deprecated in favour of `aliasHeadersStrategy` (`keep` default, `delete`, `reject`) | neither is set in `traefik.yml.tmpl`. **3.7.12+ logs a warning per entrypoint at every start while the option is unset** — `aliasHeadersStrategy is not configured: the request headers whose name aliases another header name … are forwarded`. Expected at the default; the option and its values are documented in the template |
| 3.7.9 | HTTP/1 `CONNECT` rejected with 501 | no router here uses CONNECT |
| 3.7.7 | bare `` Host(`*`) `` becomes a catch-all | no rule here uses a bare `*` |
| 3.7.3 | `StripPrefix` / `StripPrefixRegex` reject with 400 when stripping yields a non-normalized path; `BasicAuth` with no users returns 404 | `apps/seafile` and `apps/seafile-pro` strip `/sdoc-server` |
| 3.6.14 | `trustForwardHeader` on ForwardAuth deprecated in favour of entrypoint-level `forwardedHeaders.trustedIPs` | the commented Authentik block in `integrations.yml.tmpl` does not set it, and `traefik.yml.tmpl` carries the entrypoint list on both entrypoints — nothing to change when uncommenting |

1. Read the Traefik release notes: https://github.com/traefik/traefik/releases
2. Bump `TRAEFIK_IMAGE` in `.env`
2a. Preflight the plugin and the configuration against the new image before touching
    the running container. Copy `config/` somewhere outside the tree, strip
    `certificatesResolvers` and `providers.docker` from the copy of `traefik.yml` and
    every `certResolver:` line from the dynamic files, then:

    ```bash
    docker run -d --name tf-preflight -v /path/to/copy:/etc/traefik:ro \
      traefik:v3.x --configFile=/etc/traefik/traefik.yml
    sleep 30 && docker logs tf-preflight 2>&1 | grep -iE 'plugin|error'
    docker rm -f tf-preflight
    ```

    No ports are published and no resolver is present, so it can neither take traffic
    nor talk to an ACME endpoint. "Plugins loaded." with no error line is the answer.
3. Re-render (no changes expected, but catches any env drift):

   ```bash
   ./ops/scripts/render.sh
   ./ops/scripts/validate.sh
   ```

4. `docker compose pull && docker compose up -d` — `pull` is what moves a running
   container onto a new patch of the same minor tag. Without it, `v3.6` keeps the digest
   it started with: the test host ran 3.6.10 (built 2026-03-06) while the tag resolved to
   3.6.25. Confirm with `docker exec <container> traefik version`, not with the tag.
5. Verify:

   ```bash
   docker compose ps                      # traefik healthy
   docker compose logs traefik --tail 100 # no plugin / config errors
   curl -fsSI https://<TRAEFIK_DASHBOARD_HOST>/api/rawdata
   ```

### Major bump (`v3` → `v4`, when released)

1. **Stop.** Read the full migration guide end-to-end before touching anything.
2. Back up rendered config + ACME state:

   ```bash
   tar czf traefik-$(date +%Y%m%d).tgz config/ volumes/letsencrypt/
   ```

3. Port the templates to the new format — router, middleware, and TLS option schemas tend to change between majors.
4. Test in a separate host or with a throwaway cert resolver before swapping the production container.

### Socket-proxy bump

1. Read the release notes: https://github.com/Tecnativa/docker-socket-proxy/releases
2. Confirm the `ALLOW_*` / `CONTAINERS=1` etc. knobs still mean the same thing (the image occasionally adds new defaults).
3. Bump `SOCKET_PROXY_IMAGE`, restart, and verify Traefik still discovers containers:

   ```bash
   docker compose restart
   docker compose logs traefik | grep -i "provider.docker"
   ```

## Related images to keep in sync

- `tecnativa/docker-socket-proxy` — always bump alongside Traefik if the API surface changed; otherwise independent.
- CrowdSec bouncer plugin — independent of the Traefik image, but must work against the running Traefik major.

## Useful commands

```bash
# Render all templates (.tmpl -> config/)
./ops/scripts/render.sh

# Verify env + rendered files
./ops/scripts/validate.sh

# Full wipe of rendered output (templates stay)
./ops/scripts/reset-templates.sh

# Live view of current router + middleware table
curl -s https://<TRAEFIK_DASHBOARD_HOST>/api/rawdata | jq '.routers, .middlewares | keys'

# Check what the socket-proxy actually exposes
docker compose exec docker-socket-proxy env | grep -E "^(CONTAINERS|SERVICES|NETWORKS|VOLUMES|IMAGES|SYSTEM|EXEC|POST|DELETE|ALLOW_)"

# Tail the access log (written through a buffer of TRAEFIK_ACCESSLOG_BUFFER lines)
tail -f volumes/logs/access.log

# Inspect current ACME cert store
docker compose exec traefik cat /etc/traefik/acme/acme.json | jq '.[] | keys'

# Force cert renewal for one domain (clean way: delete entry + restart)
# Do NOT delete acme.json wholesale — you'll hit Let's Encrypt rate limits.
```

## Related docs in this repo

- `README.md` — user-facing setup, security policies, CrowdSec integration guide, incident runbook
- `ops/templates/` — all `.tmpl` source files
- `ops/scripts/validate.sh` — canonical list of required env vars
