# AppSec — Application Security (WAF)

CrowdSec's request-level inspection layer. Opt-in and disabled by default.

---

## What AppSec is — and how it differs from scenario detection

CrowdSec operates two distinct protection mechanisms. Understanding the difference matters
before enabling AppSec.

**Scenario detection** (Phases 1–3) works asynchronously against log events. The engine
reads Traefik access logs, evaluates patterns over time (e.g., 10 failed login attempts in
5 minutes), and creates ban decisions stored in the LAPI. Those decisions are enforced by
reverse-proxy remediation (HTTP 403) and host-firewall remediation (packet drop). One ban blocks
all future requests from that IP until the decision expires.

**AppSec** works synchronously, per request, inline. When AppSec is enabled, the Traefik
bouncer forwards each incoming HTTP request to the AppSec engine at `crowdsec:7422` before
passing it to the application. The engine applies WAF rules against the request (method,
path, headers, body). If a rule matches, the bouncer returns HTTP 403 immediately and the
request never reaches the application. If no rule matches, the request proceeds normally.

Key distinction: **a single AppSec block is not a ban.** The request is refused, no LAPI
decision follows from it alone, and the next request with a different payload passes.
**Repeated blocks are**: every in-band block is also an event for the scenario
`crowdsecurity/appsec-native` (installed with the rule collections), which bans the source
address after its fourth block within the bucket's leak (capacity 3, leak 30 s).
Measured (v1.7.8): four false-positive blocks from one address
produced the ban decision (in simulation mode for the test). A user who trips a false
positive and retries a few times is then locked out of every router, not just the one
request. Addresses in `crowdsecurity/whitelists` (loopback and the RFC 1918 ranges) never
reach the scenario.

```text
Scenario detection path (asynchronous):
  Traefik access log → CrowdSec engine → scenario matches → LAPI decision → ban (IP-scope)

AppSec path (synchronous, per-request):
  Incoming request → Traefik bouncer → AppSec engine at :7422 → rule matches? → block or allow
```

The two mechanisms complement each other. Scenario detection catches behavioral patterns
over time; AppSec catches known attack signatures in individual requests.

---

## Current blueprint state

| Item | State |
|---|---|
| AppSec engine | Installed and running inside the CrowdSec container |
| AppSec port | Listening on `crowdsec:7422`, reachable only on the `crowdsec-security` network |
| AppSec rule sets | Installed via `CROWDSEC_COLLECTIONS` in `.env` |
| AppSec enforcement | **Disabled by default** (`crowdsecAppsecEnabled: false` in the Traefik bouncer config) |
| AppSec on the proxy | Off — `CROWDSEC_APPSEC_ENABLED=false` in `core/traefik/.env`; the entrypoint carries `threat-crowdsec`, not `threat-crowdsec-appsec` |

The AppSec engine is ready to receive requests but the Traefik bouncer is not sending any.
No change to `config/appsec.yaml` or any app configuration is needed to keep AppSec in
this disabled state.

---

## Active rule sets

Two collections install AppSec rule sets via `CROWDSEC_COLLECTIONS` in `.env`:

### `crowdsecurity/appsec-generic-rules`

General-purpose WAF signatures. The table is the collection's stated scope; measured
(v1.7.8, collection 1.1), **none of these test requests was blocked**:
`' OR '1'='1` and `UNION SELECT` in the query, SQL in form and JSON bodies, `<script>`,
`onerror=` and `javascript:` in query, form and JSON, `../../etc/passwd` plain and encoded,
and `;cat /etc/passwd`. Only the virtual-patching rule for `/.env` answered 403. The
generic rules target narrower signatures than the categories suggest; for the classes
below, CRS is what matches (see "The Core Rule Set collections").

| Category | What it detects |
|---|---|
| SQL injection | SELECT, UNION, INSERT patterns in query strings, POST bodies, and headers; encoded variants |
| Cross-site scripting (XSS) | `<script>`, event handlers, JavaScript URIs in input fields and headers |
| Path traversal | `../`, `..%2F`, and other encoded forms in paths and parameters |
| Command injection | Shell metacharacters (`;`, `&&`, `\|`) in parameters that reach server-side execution |
| Local file inclusion | References to `/etc/passwd`, `/proc/self`, and other system file paths in parameters |
| Remote file inclusion | HTTP/FTP URLs in parameters that could cause server-side fetch |
| HTTP method anomalies | Unusual or malformed HTTP methods not expected in standard web traffic |

### `crowdsecurity/appsec-virtual-patching`

CVE-specific patches for known vulnerabilities in widely deployed software. These rules
block specific exploit payloads without requiring the underlying application to be updated.
Examples include Log4Shell (`CVE-2021-44228`), Spring4Shell, and exploit patterns for
common CMS vulnerabilities.

Unlike generic rules, virtual patches target precise exploit signatures. False positive
rates are lower for these rules, but they are also narrower — they protect against known
vulnerabilities, not novel attack variations.

Neither collection generates an exhaustive rule list here — use
`docker exec crowdsec cscli appsec-rules list` to inspect installed rules on a running
instance.

---

## The engine is Coraza, and the Core Rule Set is available

CrowdSec's AppSec engine is [Coraza](https://github.com/corazawaf/coraza), the
open-source successor to ModSecurity. Rules are written in SecLang, the same syntax
ModSecurity used, which is why `cscli appsec-rules` output looks the way it does and why
the OWASP Core Rule Set runs here at all.

That answers the question a reader arrives with: **a Coraza WAF with the OWASP Core Rule
Set does not need a second piece of software.** It is the engine already in this container.

### The Core Rule Set collections

Two hub collections carry CRS, and **neither is installed by this stack**. Each needs two
edits: the collection in `CROWDSEC_COLLECTIONS` in `.env`, and its AppSec configuration in
`config/appsec.yaml` under `appsec_configs` — installed without the second, the rules are
present and nothing evaluates them.

| Collection | AppSec configuration | Behaviour |
|---|---|---|
| `crowdsecurity/appsec-crs` | `crowdsecurity/crs` | out of band — the request passes, each match is an alert, and the scenario `crowdsecurity/crowdsec-appsec-outofband` bans the address after more than five matching requests (leak 30 s) |
| `crowdsecurity/appsec-crs-inband` | `crowdsecurity/crs-inband` | in band — the request is refused; repeated blocks ban through `crowdsecurity/appsec-native` |

So "out of band" is not "log only": a client whose ordinary requests match CRS is banned
from every router after six of them. To watch without that consequence, put the scenario
in simulation first: `docker exec crowdsec cscli simulation enable
crowdsecurity/crowdsec-appsec-outofband` (and `crowdsecurity/appsec-native` for in band).

Measured (2026-11-03, CrowdSec v1.7.8; the engine is
`github.com/crowdsecurity/coraza/v3 v3.3.3-crowdsec.20251113`, CrowdSec's fork in place of
`corazawaf/coraza v3.7.0`; the rules `OWASP_CRS/4.0.0-rc1`, paranoia level 1, inbound
threshold 5), through Traefik from a loopback probe:

| Request | Shipped rules | CRS in band |
|---|---|---|
| SQL injection in query, form and JSON (4 patterns) | pass | 403 |
| XSS in query, form and JSON (3 patterns) | pass | 403 |
| Path traversal, plain and encoded; `;cat /etc/passwd` | pass | 403 |
| `/.env` | 403 | 403 |
| GET, form with apostrophes and SQL words in prose, JSON with HTML, multipart upload | pass | pass |
| JSON with a fenced shell snippet (`ls -la /var/log && …`) | pass | **403** (RCE rules, score 25) |
| PUT, PATCH, DELETE with ordinary JSON | pass | **403** (911100, method not allowed) |
| Nextcloud WebDAV: MKCOL, PUT, PROPFIND, PROPPATCH, COPY, MOVE, DELETE | pass | **403** (OCS passes) |
| the same with `crowdsecurity/appsec-crs-exclusion-plugin-nextcloud` | — | pass |
| Ghost: the staff device code (`PUT /ghost/api/admin/session/verify/`) | pass | **403** — staff cannot sign in |
| Paperless-ngx UI login and upload, listmonk, Easy!Appointments, Immich upload | pass | pass |

The exclusion plugins act on request paths, for every host behind the entrypoint. Ghost and
any API that uses PUT, PATCH or DELETE need `tx.allowed_methods` widened — a change for every
router, since AppSec has no per-router choice here.

Cost, median of 100 requests each: GET 1.7 ms without AppSec, 2.4 ms with the shipped rules,
3.8 ms with CRS; a 2 kB JSON POST 1.9 / 4.1 / 22.9 ms; a 200 kB multipart upload 12.0 /
21.6 / 17.4 ms. CrowdSec's memory went from 59 MiB to 108 MiB (peak 194 MiB) with CRS
loaded.

The result for this blueprint: CRS blocks the attack classes the shipped rules let through,
and in band it breaks WebDAV without the plugin, Ghost's staff login and every PUT/PATCH/DELETE
API. It stays off by default.

They are left out here for a reason worth checking before you add them: the rule files
CrowdSec serves identify themselves as `OWASP_CRS/4.0.0-rc1`, a release candidate, while
the Core Rule Set project's current release is v4.29.0 from 2026-08-17. Verify it yourself
rather than trusting this line, since it will age:

```bash
curl -s https://hub-data.crowdsec.net/appsec/crs/REQUEST-901-INITIALIZATION.conf \
    | grep SecComponentSignature
# checked 2026-09-24 → SecComponentSignature "OWASP_CRS/4.0.0-rc1"
```

The two collections this stack does install — `appsec-generic-rules` and
`appsec-virtual-patching` — are maintained by CrowdSec directly and do not carry that gap.

### Why Coraza is not run in front of Traefik instead

Running Coraza as its own layer ahead of the proxy was considered and not taken:

- The Traefik WASM extension is the only open-source route, and Coraza's own README lists
  it as "experimental, needs a maintainer". Its newest release, v0.3.0, is from
  2024-10-29.
- Traefik's native Coraza integration belongs to Traefik Hub, a commercial product.
- Two WAFs inline is not an improvement. Each request would be evaluated twice, false
  positives would come from two rule sets, and a block would have two possible origins to
  diagnose.

If the Traefik extension finds a maintainer and cuts a current release, the trade changes
and this section should be revisited.

---

## Enabling AppSec safely

AppSec is enabled for the deployment: `CROWDSEC_APPSEC_ENABLED=true` in
`core/traefik/.env` places `threat-crowdsec-appsec@file` on the `websecure`
entrypoint instead of `threat-crowdsec@file`, so every router's requests go to
AppSec — there is no per-router choice. The two middlewares in
`core/traefik/ops/templates/dynamic/crowdsec.yml.tmpl` differ in exactly
`crowdsecAppsecEnabled`, and both ship with the failure flags `false`. The file is
rendered only with `CROWDSEC_BOUNCER_ENABLED=true`; the entrypoint list is static
configuration, applied on a recreate of the Traefik container.

**Do not flip this switch directly to fail-closed.** If AppSec is unreachable at the
moment Traefik evaluates a request and `crowdsecAppsecUnreachableBlock` is `true`, every
request returns 403 — including your own access to the Traefik dashboard, Portainer, and
any other service behind Traefik. Enable incrementally.

### Recommended progression

#### Step 1 — Verify AppSec is reachable from Traefik

Before enabling, confirm the AppSec port is accessible from inside the Traefik container:

```bash
# From the Traefik container, reach the AppSec health endpoint:
docker exec traefik wget -q --spider http://crowdsec:7422/ 2>&1
# Exit code 0 or a "Connection refused" → port exists.
# "Name resolution failure" → containers are not on the same network.

# Alternative: check that both containers share the crowdsec-security network:
docker inspect crowdsec | grep -A5 '"Networks"'
docker inspect traefik | grep -A5 '"Networks"'
# Both must show crowdsec-security.
```

`crowdsec-security` is created by `core/traefik` and joined by `core/crowdsec` as an
external network. If either container is missing from it, AppSec is unreachable from
Traefik regardless of the flag settings. CrowdSec does not join `proxy-public`, so its
absence there is the intended state and not the fault.

#### Step 2 — Enable AppSec with fail-open

AppSec is a deployment switch, so this step covers every router at once; read the
false-positive table below for every public application first, and prove the
path on `apps/whoami` as [profiles.md](profiles.md) describes:

```ini
# core/traefik/.env
CROWDSEC_APPSEC_ENABLED=true
```

```bash
# in core/traefik
./ops/scripts/render.sh && ./ops/scripts/validate.sh
docker compose up -d --force-recreate traefik   # the entrypoint list is static configuration
```

The middleware as rendered already carries the fail-open flags:

```yaml
crowdsecAppsecEnabled: true
crowdsecAppsecHost: crowdsec:7422
crowdsecAppsecFailureBlock: false        # fail-open on any unexpected AppSec status
crowdsecAppsecUnreachableBlock: false    # fail-open if AppSec unreachable
```

No template is edited, and no stack's label changes: the switch moves the entrypoint
from `threat-crowdsec` to `threat-crowdsec-appsec`, which is static configuration — a
plain `docker compose up -d` does not recreate Traefik for it, `--force-recreate` does.
Measured (2026-11-01): the shipped rule sets answered a virtual-patching match
(`/.env`) with 403 on both address families; with the engine stopped the same request
passed — the fail-open flags at work.

From plugin v1.8.2 `crowdsecAppsecFailureBlock` decides for every unexpected AppSec
status. A `401`, the answer to a rejected key, counts as one; before v1.8.2 it always
blocked. With `false` a rejected key lets requests pass uninspected, and the plugin
logs `appsecQuery:unexpectedStatus statusCode:401` at INFO in the Traefik container log.
Bans still apply. After a key change, check AppSec once: on a route that opens for
you, a request for `/.env` must answer 403. Repeated matches can ban your address.

The AppSec flags cover AppSec only. The decision stream has its own: the plugin's
`updateMaxFailure`, whose default 0 blocks **every** request from the first failed decision
pull until the next good one. Measured (2026-11-03): with the engine
stopped for 70 s every router answered 403 from 12 s after the stop to 46 s after the
engine was healthy again — two minutes; a restart shorter than one pull interval (60 s)
passed unnoticed, which is what the 2026-11-01 test saw. The template now sets
`updateMaxFailure: -1`; with it the same 70 s stop left every request at 200.

#### Step 3 — Observe behavior

Monitor for AppSec blocks across your applications before tightening failure behavior:

```bash
# Stream CrowdSec engine logs — AppSec block events appear here:
docker compose -f core/crowdsec/docker-compose.yml logs -f crowdsec | grep -i appsec

# Check overall metrics (confirm the appsec subcommand exists on your installed version):
docker exec crowdsec cscli metrics show appsec
# If the subcommand is not recognised, list available metric groups with:
docker exec crowdsec cscli metrics show --help
```

Run this for a representative period — at least a few days of real traffic. Look for
false positives in the applications you have protected. See the
[Application-specific false positives](#application-specific-false-positives) section
to know what to expect.

#### Step 4 — Tighten failure behavior (optional)

Only after AppSec has been stable and you understand the false-positive rate:

```yaml
crowdsecAppsecFailureBlock: true        # block on any unexpected AppSec status
crowdsecAppsecUnreachableBlock: true    # block if AppSec endpoint unreachable
```

**Before setting `crowdsecAppsecUnreachableBlock: true`**, confirm that:

- The CrowdSec container starts reliably and before Traefik
- You have an out-of-band access path (Tailscale, cloud console) in case all HTTP access
  is cut off by a startup race condition

These settings provide stronger security guarantees at the cost of a harder failure mode.
They are appropriate for high-security deployments where a failed WAF should be treated as
a security incident, not a transparent pass-through.

---

## Diagnosing AppSec blocks

When a request returns 403, the cause is one of two things: a LAPI IP ban (reverse-proxy remediation
enforcement) or an AppSec rule match. They produce the same HTTP response but require
different remediation.

### Distinguish AppSec block from IP ban

```bash
# 1. Is there an active ban for the IP in question?
docker exec crowdsec cscli decisions list --ip <affected-ip>
# If a decision exists → this is an IP ban from remediation, not AppSec.
# If no decision exists → the block is from AppSec (or something else upstream).

# 2. Check for AppSec block events in the engine log:
docker compose logs crowdsec | grep -i "appsec\|waf\|blocked" | tail -20

# 3. Check AppSec metrics for block counts (verify subcommand exists on your version):
docker exec crowdsec cscli metrics show appsec
# A non-zero "blocked" count confirms AppSec is firing.
# If unrecognised: docker exec crowdsec cscli metrics show --help
```

### Identify which rule fired

AppSec block events in the CrowdSec engine log include the rule name and the matched
content. Enable debug logging temporarily if needed:

```bash
# Stream engine logs with AppSec context:
docker compose logs -f crowdsec 2>&1 | grep -A5 -i "appsec"

# The block event shows:
#   - rule name (e.g., crowdsecurity/sql-injection-detection)
#   - matched parameter (query string key, header name, body field)
#   - matched value excerpt
```

### Determine if it is a false positive

A false positive has all of the following characteristics:

- The request is from a known-legitimate source (your own browser, a sync client, a
  webhook from a service you control)
- The request content is intentional and expected for the application
- Removing or changing the flagged content makes the request succeed

Compare the matched content against the
[Application-specific false positives](#application-specific-false-positives) table.
If it matches a known pattern, the block is almost certainly a false positive.

---

## Application-specific false positives

These patterns are known to trigger AppSec rules in the contexts described. They are
not bugs in either the application or the rule set — they are cases where general WAF
signatures match legitimate application traffic.

| Application | Trigger pattern | Why it fires | Recommended response |
|---|---|---|---|
| **Nextcloud** | WebDAV methods: `PROPFIND`, `PROPPATCH`, `MKCOL`, `MOVE`, `COPY` | HTTP method anomaly rules flag methods outside `GET`/`POST`/`PUT`/`DELETE` | Write a custom exclusion for the Nextcloud host and `/remote.php/dav/` path prefix, excluding HTTP method checks |
| **Nextcloud** | CalDAV/CardDAV XML request bodies | XSS rules match `<` characters in XML body without understanding `Content-Type: application/xml` context | Exclude the `/remote.php/dav/` path from XSS body inspection, or exclude the CalDAV content-type |
| **Nextcloud** | Large file uploads via desktop client (`PUT /remote.php/dav/files/`) | Binary file content scanned by generic rules; arbitrary binary contains byte patterns matching SQL or script signatures | Exclude the Nextcloud upload path from body inspection rules; consider size-based body inspection limits |
| **Paperless-ngx** | Document upload (`POST /api/documents/post_document/`) | PDF and DOCX files contain arbitrary text including SQL-like strings in metadata, embedded scripts in PDF actions, and OCR output with special characters | Exclude the document upload endpoint from body content rules; document content is opaque data, not user-controlled input in the injection sense |
| **Authentik** | SAML POST binding to `/source/saml/` | SAML assertions are base64-encoded XML in a form POST; the XML container around the payload can trigger XML injection rules | Exclude the Authentik SAML endpoint from XML injection rules; the SAML payload is cryptographically signed and validated by Authentik |
| **Authentik** | OAuth2 flows with long JWTs in Authorization or request body | Long tokens, large header values, and structured OAuth payloads may occasionally match patterns in generic WAF rules inspecting header length, encoding, or payload structure | If a specific rule fires, scope an exclusion to the Authentik OAuth endpoint and the matched rule; investigate before writing a broad exclusion |
| **WordPress** | Gutenberg editor POST bodies (`/wp-json/wp/v2/`) | Editor content includes raw HTML, shortcodes (`[gallery]`), and template tags — all match XSS and template injection signatures | Exclude `/wp-json/` from XSS body inspection for authenticated sessions, or add the WordPress admin IP to the whitelist |
| **WordPress** | Media upload (`/wp-admin/async-upload.php`) | Same as Paperless: binary file content scanned | Exclude the WordPress media upload endpoint from body inspection |
| **Seafile** | File sync chunked upload (`PUT /seafhttp/`) | Seafile desktop client sends binary file chunks; binary content matches generic injection signatures | Exclude the Seafile sync upload path from body inspection rules |
| **Invoice Ninja** | Payment webhook callbacks | Stripe/PayPal webhook JSON includes billing address fields with apostrophes, hyphenated names, and special characters that match SQL injection patterns | Exclude the Invoice Ninja webhook endpoint from SQL injection rules; webhook payloads arrive from known provider IP ranges and carry HMAC signatures |
| **Invoice Ninja** | Invoice PDF generation | HTML content of invoice templates passed as POST parameters includes inline styles and layout HTML that triggers XSS rules | Exclude the PDF generation endpoint from XSS body rules; the content is operator-defined template HTML, not untrusted user input |

**General pattern:** AppSec false positives in this stack cluster around three root causes:

1. Non-standard HTTP methods (WebDAV)
2. Binary file uploads (any application)
3. Rich content (HTML, XML, JSON with operator-authored content) sent in request bodies

---

## Tuning and exclusions

When a false positive is confirmed, the appropriate response is a CrowdSec AppSec
exclusion — a configuration entry that tells the AppSec engine to skip specific rules
for specific request attributes (path prefix, HTTP method, header value, content-type).

### When exclusions are appropriate

Use an exclusion when:

- The trigger is a known false positive in a specific application context (see table above)
- The matched content is operator-controlled or cryptographically validated at the
  application layer (SAML assertions, HMAC-signed webhooks)
- Disabling AppSec entirely for the application would remove protection from other
  endpoints that benefit from it

Do not write exclusions for:

- Unknown blocks where the source or content is unclear — investigate first
- Broad path prefixes that cover most of the application — this neutralizes the protection
- Rules that haven't been confirmed as false positives — a firing rule may be a real attack

### Exclusion mechanics

CrowdSec AppSec exclusions are written in YAML and mounted into the engine configuration.
The general structure targets a rule or rule set and narrows the exclusion to specific
request attributes:

```yaml
# volumes/config/appsec/exclusions.yaml
# (exact schema — verify against installed AppSec version)
exclusions:
  - rules_group: crowdsecurity/xss-detection      # or a specific rule ID
    conditions:
      - and:
        - request.path StartsWith /remote.php/dav/
          # limit: only exclude XSS rules on this path, not globally
```

Mount the file and restart the engine. Always scope exclusions as narrowly as possible:

- Prefer path prefix over entire host
- Prefer specific rule or rule group over all rules
- Prefer specific HTTP method over all methods

### Risk of over-exclusion

Each exclusion removes a protection for the scoped requests. Broad exclusions — excluding
an entire rule set for an entire application — are operationally equivalent to disabling
AppSec for that application. The risk is that a real attack payload arrives on an excluded
path and passes through unchecked.

Before writing an exclusion, verify that the false positive is genuinely not exploitable
in that context. A path like `/remote.php/dav/` is used exclusively for authenticated
file sync — XSS in that context does not have a browser victim to exploit. That reasoning
justifies the exclusion. A path like `/` on WordPress does have browser-visible output —
XSS exclusions there require more justification.

---

## Emergency disable

If AppSec is causing widespread blocking and you need to restore access immediately:

```bash
# 1. In core/traefik/.env, fall back to decision-only remediation for every router:
#      CROWDSEC_APPSEC_ENABLED=false
#    then render and recreate Traefik — the entrypoint list is static:
cd core/traefik && ./ops/scripts/render.sh && docker compose up -d --force-recreate traefik

# 2. There is no per-router state to repeat for: the switch covered every router.

# 3. Confirm AppSec is no longer being called:
docker exec crowdsec cscli metrics show appsec   # verify subcommand exists on your version
# Expected: request counts stop increasing

# 4. Blocked IPs from AppSec events are not stored as LAPI decisions —
#    there are no IP bans to clear. Access is restored immediately
#    once the config is reloaded.
```

If AppSec created any IP bans (possible if a custom profile escalates AppSec events to
decisions), check and clear them:

```bash
docker exec crowdsec cscli decisions list
docker exec crowdsec cscli decisions delete --all   # only if everything must be cleared
```

Full emergency procedures: [`docs/runbook.md`](runbook.md) → §5 Emergency Procedures.

---

## What AppSec is not

AppSec is one layer in the stack. It does not substitute for:

- **CrowdSec scenario detection** — AppSec blocks individual requests; it does not identify
  and ban persistent attackers. An attacker sending 1000 exploit attempts in sequence gets
  each attempt blocked by AppSec, but receives no IP ban unless the same traffic also
  triggers a scenario (e.g., `http-probing` from high request volume).

- **Rate limiting** — AppSec does not limit request rates. A client can send AppSec-blocked
  requests at full speed indefinitely. Use Traefik rate-limit middleware to cap request
  rates.

- **Authentication** — AppSec does not verify identity. Unauthenticated requests that pass
  all WAF rules still reach the application.

- **Application updates** — Virtual patching blocks known exploit signatures for unpatched
  applications, but new CVE exploit variants may not match existing signatures immediately.
  Virtual patches reduce risk; they do not replace patching.

- **Good application security** — AppSec does not sanitize input, enforce access control,
  or validate application logic. These responsibilities belong to the application.

The most effective posture is layered: scenario detection handles behavioral threats, AppSec
handles known exploit signatures, rate limiting handles volume abuse, authentication handles
access control, and applications handle their own input validation.
