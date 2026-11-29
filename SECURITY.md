# MetroFlow — Security Implementation

What's actually built, where it lives, and what it does not cover. Every item
below is verified against the current code, CI config or tests in this
repository — nothing here is aspirational. Cross-references to the test
workbook (`SEC-00x`) match the PBL documentation's Security Test Cases table.

## 1. Authentication

- **Mechanism**: API-issued session tokens, not Supabase Auth. The API owns
  the only database connection; neither client ever talks to Supabase
  directly (`docs/final document/TSD.md` ADR-021).
- **Token format**: HS256 JWT, 24-hour expiry, signed with `JWT_SECRET`
  (`backend/auth_utils.py`). `create_access_token`/`get_current_user` are the
  only places a token is minted or read.
- **Password storage**: `bcrypt.hashpw` with a fresh salt per password
  (`backend/main.py`); never a reversible encoding, never stored in plain
  text.
- **Bootstrap account**: the dispatcher seed account is provisioned at
  startup from `METROFLOW_ADMIN_EMAIL`/`METROFLOW_ADMIN_PASSWORD`
  env vars, never a hardcoded credential.

## 2. Authorization (RBAC)

- Four roles: `SUPER_ADMIN`, `ADMIN`, `RESPONDER`, `PUBLIC_DRIVER`
  (`backend/models.py`). `ADMIN_ROLES = {ADMIN, SUPER_ADMIN}` and
  `DRIVER_ROLES = {RESPONDER, PUBLIC_DRIVER}` are kept as two explicit sets
  rather than inferred, so a route can't silently admit the wrong side.
- `require_roles(*roles)` builds a FastAPI dependency per route
  (`backend/auth_utils.py`) — authentication (401, "who is calling") and
  authorization (403, "may they do this") are separate checks, and the
  dependency pattern means a route can't forget the check and still pass
  review.
- Every mutating LGU route (hazards, vehicles, sensors, users, dispatch)
  declares its allowed roles explicitly; self-registration always produces a
  `PUBLIC_DRIVER` account, never an elevated one.

## 3. Database security

- **Row-Level Security**: enabled on every public table, enforced in CI by
  `test_every_public_table_has_row_level_security`
  (`backend/tests/test_api_integration.py`) — this test fails the build if
  any table loses its RLS policy, so the guarantee can't silently regress.
- **Least-privilege DB role**: the API connects as `metroflow_app`, not
  `postgres` — rotated 10 Nov 2026 (migration `d7e2a9c4f815`), closing the
  earlier gap where the API bypassed RLS entirely by connecting as superuser.
- **Privilege revocation**: `anon`/`authenticated` Supabase roles have no
  grants on any table; only `postgres`/`service_role` can reach the schema
  directly, and the API itself no longer uses either.
- **Schema integrity**: Alembic owns every table (`alembic check` fails CI on
  drift); there is no `create_all` at runtime that could silently diverge
  from the migration history.

## 4. Rate limiting

Fixed-window counters backed by one `rate_limit_counters` table
(`backend/rate_limit.py`), not an in-process dictionary — a serverless
instance can die between requests, so the counter has to live somewhere every
instance can reach. Default ceilings per minute (`backend/config.py`,
override-able per environment):

| Route | Limit/min |
| --- | --- |
| Login | 15 |
| Registration | 10 |
| SOS creation | 20 |
| Rain simulation | 12 |
| Report submission | 12 |

## 5. Evidence / upload security

- **Intake validation**: every uploaded photo is MIME-sniffed, capped at 4 MB,
  and SHA-256 hashed before storage (`backend/reports.py`).
- **Metadata stripping (SEC-004)**: `reports.strip_exif` re-encodes every
  photo through Pillow before it's stored — the bytes actually served are the
  re-encoded copy, not the original upload, so embedded EXIF (GPS, device
  make, timestamps) never reaches a viewer. If Pillow can't decode an image
  that passed MIME sniffing, the function fails open and stores the original
  bytes rather than rejecting a legitimate report — logged, not silent.
- EXIF is still parsed from the *original* bytes first (for the report's own
  metadata fields) before the re-encode discards it from what's served.

## 6. Audit trail

- **Tamper-evident hash chain** (`backend/audit.py`, SEC-006): every
  privileged action (hazard publish, SOS assign/confirm/undo, user
  create/update/delete, vehicle changes, moderation decisions) writes one
  `audit_logs` row in the *same transaction* as the change it describes.
  Each row's SHA-256 digest covers its own fields plus the previous row's
  digest, so editing or deleting a historical entry breaks every link after
  it. `GET /api/v1/audit/verify` walks the chain and reports where it breaks.
- Scope is stated honestly in-code: this detects tampering by someone without
  direct database write access; it is not a defense against an attacker who
  can both edit rows and recompute the chain. That would need an append-only
  external store, which isn't built.
- **Export**: `GET /api/v1/audit/export` (admin-only) produces a CSV for
  offline review.

## 7. PII protection

- Phone numbers are masked by default in the admin portal
  (`maskPhoneNumber`, `metroflow-admin/lib/incidents.ts`) — `+63 9** *** ****`
  pattern, not full digits.
- No vulnerable-person counts or specific crew names are ever rendered in the
  portal (UI/UX audit constraint, enforced by omission — the fields don't
  exist in the schema the portal reads).
- **Driver location rounding**: vehicle telemetry coordinates are rounded to
  a ~50 m grid (`_round_to_grid`, `backend/main.py`) before being stored, so
  the stored fix is coarser than the device's real GPS precision.

## 8. Transport and HTTP security

- Baseline security headers on every response (`add_security_headers`
  middleware, `backend/main.py`): `X-Content-Type-Options: nosniff`,
  `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `Cross-Origin-Resource-Policy: cross-origin` (deliberately not
  `same-origin`, since the portal and driver app call the API from origins
  the API doesn't control).
- CORS origins are environment-configured (`METROFLOW_CORS_ORIGINS`), not a
  wildcard with credentials — `allow_credentials` is only set when the origin
  list isn't `*`.
- GZip compression is unrelated to security but shares the middleware stack —
  noted here only so the list above isn't mistaken for the whole thing.

## 9. Secrets management

- No credentials are committed: `backend/.env`, `metroflow-admin/.env.local`,
  `metroflow-mobile/.env` are all git-ignored; runtime secrets live in Vercel
  project environment variables, not the repository.
- Public keys exposed to clients are `NEXT_PUBLIC_*`/`EXPO_PUBLIC_*` only
  (API base URL) — no Supabase key ships to either client, consistent with
  "neither client talks to Supabase directly" (ADR-021).

## 10. Automated security scanning (CI)

- **GitHub CodeQL** (`security-extended` query suite), two languages —
  Python (FastAPI) and TypeScript/JavaScript (Next.js) — on every push to
  `main`, every PR, and weekly on a schedule (`.github/workflows/codeql.yml`).
  Runs natively since the repository went public (10 Nov 2026); 0 High/Medium
  alerts as of the last recorded scan.
- **OWASP ZAP API scan**, weekly + on-demand (`.github/workflows/security-zap.yml`):
  brings up the real stack (PostGIS + Redis + FastAPI) in Docker Compose and
  scans the live OpenAPI surface, not just the spec — so it exercises actual
  middleware, serialization and CORS behavior. Rate limits are raised for the
  scan run only (`METROFLOW_RATE_LIMIT_*_PER_MIN=1000`), since ZAP's own
  probe traffic would otherwise trip the production-sized ceilings and get
  misread as a SQL-injection differential — a confirmed false-positive
  pattern (DEF-003, recurring as DEF-007 on `/api/v1/sos`), not a real
  finding, since every affected route uses parameterized queries or no SQL
  at all.

## 11. Backup and recovery

- `scripts/backup-db.sh` runs a nightly `pg_dump` (14-dump retention,
  git-ignored output) via a local launchd job, since the hosted Supabase free
  tier has no managed backups or PITR (`backups: []`, `pitr_enabled: false`
  — confirmed from the Management API, not assumed).
- Drilled on the hosted cluster: dump → restore into a scratch database →
  every table's row count matched production exactly → scratch database
  dropped. RPO ≤ 24h / RTO ≤ 1h are defined against this mechanism, not an
  unverified target.
- A restore *over* production stays a go-ahead-gated manual step — the
  runbook never runs unattended against the live database.

## 12. What this does not cover (known gaps)

Honest boundaries, not a todo list dressed as a feature:

- **DEF-006 (Open)**: `POST /api/v1/sos` validates GPS-fix freshness
  client-side only (60-second window); there is no server-side timestamp
  rejection. A compromised or buggy client could submit a stale fix as if it
  were current.
- **DEF-007 / SEC-008 (Open)**: the ZAP false-positive pattern (see §10)
  recurred on `/api/v1/sos` in the 23 Nov CI run; the rate-limit override has
  been extended to cover it, but a green confirming scan hasn't run yet.
- **No WAF / edge rate limiting**: rate limiting is enforced at the
  application layer via the database (§4), since edge-level rate limiting is
  a paid Vercel feature this deployment doesn't use. This is a documented,
  deliberate tradeoff (TSD LIM-025), not an oversight.
- **No device-level identity for driver telemetry**: there is no device ID
  separate from `vehicle_id`, so the location-rounding control (§7) can't be
  paired with per-device hashing — there's nothing to hash that isn't already
  the vehicle's own identifier.
