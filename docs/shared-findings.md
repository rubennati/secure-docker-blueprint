# Shared findings

Findings that come with a base image several stacks use. Each stack's README names the
finding and its image under `## Open findings` and links here; the recorded exceptions
are in [`.trivy-baseline.json`](../.trivy-baseline.json).

## gosu

**Finding:** CVE-2025-68121, CRITICAL, in the Go runtime of `gosu`, the helper that
drops root privileges when a database container starts.

**Images:** `postgres`, `mariadb`, `mysql`, `mongo`, `pgvector/pgvector` and
`pgautoupgrade/pgautoupgrade`.

**Why it stays:** every current image of these lines ships an affected gosu build, so no
other tag removes the finding. It clears when upstream ships a gosu built with a fixed
Go.

**Risk:** the flaw is in TLS session resumption. gosu opens no network connection, so the
affected code is not reached.
