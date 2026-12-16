# Rate limiting

Last updated: 2026-12-16

Interchange has more than one limiter. They all call the same function, `consumeRateLimit` (`core/gateway/rate-limit.ts:64`), which counts requests per key in one-minute fixed windows in the `rate_limit_bucket` table, unless a caller passes a longer window. This document lists every limiter, its key, its default and where it lives, then explains what a rejected caller sees and the limits of the mechanism. For the security reasoning behind the inbound and admin limits, see [security.md](security.md).

## The limiters

| Limiter | Key | Default | Source |
|---|---|---|---|
| Inbound per IP | `ip:<address>` (IPv4 whole, IPv6 as its `/64` prefix, a mapped address as IPv4) | 250 per minute (`DEFAULT_IP_RPM`), override with `RATE_LIMIT_IP_RPM` | `core/gateway/rate-limit.ts:17`, `core/gateway/rate-limit.ts:34-38`, `src/app/api/inbound/[systemCode]/[endpoint]/route.ts:264` (the `OPTIONS` preflight spends the same bucket at `route.ts:103`) |
| Inbound per system | `sys:<code>` | The system's own `rateLimitRpm` | `src/app/api/inbound/[systemCode]/[endpoint]/route.ts:322` |
| Inbound per endpoint | `sys:<code>:<endpoint>` | The endpoint's own `limit.rpm` (only for a system that declares endpoint limits) | `src/app/api/inbound/[systemCode]/[endpoint]/route.ts:352` |
| Admin API per IP | `admin:ip:<address>` (same address rule as the inbound per-IP key) | 300 per minute (`DEFAULT_ADMIN_IP_RPM`), override with `ADMIN_RATE_LIMIT_IP_RPM` | `core/http/with-admin.ts:128`, `core/http/with-admin.ts:133-136`, `core/http/with-admin.ts:150` |
| Admin API per user | `admin:user:<user id>` | 120 per minute (`DEFAULT_ADMIN_USER_RPM`), override with `ADMIN_RATE_LIMIT_USER_RPM` | `core/http/with-admin.ts:129`, `core/http/with-admin.ts:165` |
| Admin export per user | `admin:export:<user id>` | 20 per 600,000 ms (`EXPORT_BUDGET`), spent before the read and refunded when no file results, except a 413 (deliberately not refunded, see "Exports (P10a)" below) | `core/services/export-guard.ts` |
| Login per address | `login:ip:<address>` (IPv4, or the IPv6 /64 prefix) | 50 per 15 minutes (`LOGIN_IP_LIMIT`) | `core/auth/login.ts` (`LOGIN_IP_LIMIT`, `authenticateCredentials`) |
| Login per email and address | `login:pair:<hash of the normalised email and the address>` | 10 per 15 minutes (`LOGIN_PAIR_LIMIT`) | `core/auth/login.ts` (`LOGIN_PAIR_LIMIT`, `authenticateCredentials`) |
| Login per email, all addresses | `login:email:<hash of the normalised email>` | 30 password checks per 15 minutes, charged before the check and given back on success (`LOGIN_EMAIL_CEILING`); skipped by a known-good pair | `core/auth/login.ts` (`LOGIN_EMAIL_CEILING`, `authenticateCredentials`) |
| Profile update per user | `profile:user:<user id>` | 10 per minute (`PROFILE_UPDATE_LIMIT`) | `core/services/profile.ts:19`, `core/services/profile.ts:29` |
| Change password per user | `pwchange:user:<user id>` | 5 per 15 minutes (`PWCHANGE_LIMIT`, `PWCHANGE_WINDOW_MS`) | `core/services/profile.ts:20-21`, `core/services/profile.ts:49` |
| Credential reveal (system credential) | `admin:reveal:<user id>` | 10 per 10 minutes (`DEFAULT_REVEAL_LIMIT`, `REVEAL_WINDOW_MS`), override the count with `CREDENTIALS_REVEAL_LIMIT` | `core/services/credentials.ts:798-804`, `core/services/credentials.ts:823` |
| Credential reveal (integration type default) | `admin:reveal:<user id>` (the same bucket) | Same limit and window | `core/services/type-credentials.ts:232` |
| Playground validate, per user | `pg:user:<user id>:validate` | 30 per minute | `core/pure/playground.ts:12-13`, `core/pure/playground.ts:20`, `core/services/playground.ts:104` |
| Playground preflight, per user | `pg:user:<user id>:preflight` | 30 per minute | `core/pure/playground.ts:14`, `core/services/playground.ts:173` |
| Playground send, per user | `pg:user:<user id>:send` | 10 per minute | `core/pure/playground.ts:15`, `core/services/playground.ts:213` |
| Playground send, per system | `pg:sys:<system code>` | 20 per minute | `core/pure/playground.ts:16`, `core/pure/playground.ts:21`, `core/services/playground.ts:214` |
| Storage Test, per user | `admin:storage-test:<user id>` | 5 per minute | `core/services/storage.ts:61`, `core/services/storage.ts:63`, `core/services/storage.ts:374` |
| Storage Test, per system | `admin:storage-test:sys:<system id>` | 10 per minute | `core/services/storage.ts:62`, `core/services/storage.ts:378-382` |
| SFTP Test, per user | `admin:sftp-test:<user id>` | 5 per minute | `core/services/sftp.ts:37`, `core/services/sftp.ts:39`, `core/services/sftp.ts:219-223` |
| SFTP Test, per system | `admin:sftp-test:sys:<system id>` | 10 per minute | `core/services/sftp.ts:38`, `core/services/sftp.ts:230-234` |
| Alert delivery Test, per user | `admin:alert-test:<user id>` | 5 per minute (`ALERT_TEST_USER_LIMIT`, `ALERT_TEST_WINDOW_MS`) | `core/services/alert-delivery.ts:31-32`, `core/services/alert-delivery.ts:107` |

Notes on the table:

- **Order matters.** On an inbound call the per-IP bucket is spent first, before any credential work (`src/app/api/inbound/[systemCode]/[endpoint]/route.ts:263`). The per-system and per-endpoint buckets are spent only after the partner has authenticated, so a stranger cannot burn a partner's quota (`route.ts:321`). On the admin API the per-IP bucket runs before CSRF and session checks, and the per-user bucket only after authorization (`core/http/with-admin.ts:148-151`, `core/http/with-admin.ts:163-166`).
- **Env variables are read per call.** The three env-tunable limiters treat an unset, empty, non-numeric or non-positive value as "use the default" and round a fraction down (`core/gateway/rate-limit.ts:35-38`, `core/http/with-admin.ts:133-136`, `core/services/credentials.ts:801-804`).
- **Reveal is spent before the lookup.** A disabled reveal flag spends nothing, but once reveal is on, the budget is spent before the credential is looked up, so probing ids costs budget (`core/services/credentials.ts:816-823`).
- **Playground order.** The user bucket and then the system bucket are spent before the deleted, status and direction checks, so a refused call still costs budget (`core/services/playground.ts:206-214`).
- **Keys are bounded.** A key is cut to 200 characters before it is stored (`core/gateway/rate-limit.ts:18`, `core/gateway/rate-limit.ts:71`).
- **Alert delivery Test spends first.** The per-user bucket is spent before the stored setting is read, so a call with no URL set still costs budget (`core/services/alert-delivery.ts:107-112`). Delivery of real alerts is not rate limited: it is bounded by the 30 minute throttle, one POST per evaluation and 20 items per POST (see [alerting.md](alerting.md)).
- **Several limiters can apply to one request.** The admin per-IP and per-user limits sit on top of every limit below them in the admin rows (`core/http/with-admin.ts:150`, `core/http/with-admin.ts:165`).

## What a rejected caller sees

The shape depends on the surface.

| Surface | Status and body | Headers on the 429 | Source |
|---|---|---|---|
| Inbound (`/api/inbound/*`) | `429 {"error":"rate limit exceeded"}` | `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, plus `X-Request-ID` and `Vary: Origin` | `src/app/api/inbound/[systemCode]/[endpoint]/route.ts:268`, `route.ts:201-207`, `core/gateway/rate-limit.ts:101-110` |
| Inbound `OPTIONS` preflight | `429` with no body | Same four rate-limit headers, plus `X-Request-ID` and `Vary: Origin` | `src/app/api/inbound/[systemCode]/[endpoint]/route.ts:104-109` |
| Admin API, per-IP or per-user limiter | Error envelope with code `RATE_LIMITED` and message "too many requests" | `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` | `core/http/with-admin.ts:138-140`, `core/gateway/rate-limit.ts:101-110` |
| Admin API, limiter inside a service (reveal, profile, change password, playground, Storage Test, SFTP Test, Alert delivery Test) | Error envelope with code `RATE_LIMITED` and a fixed message | `Retry-After` only, no `X-RateLimit-*` | `core/http/with-admin.ts:186-192`, for example `core/services/credentials.ts:824-826` |
| Admin API, export budget (`admin:export:<user id>`) | Error envelope with code `RATE_LIMITED` | `Retry-After` only, no `X-RateLimit-*` | `core/services/export-guard.ts` |
| Admin API, all export build slots busy (XLSX and PDF) | `503` with error code `UNAVAILABLE` | `Retry-After: 5` | `core/services/export-guard.ts` |
| Login (per IP, per email and address, or per email) | No 429: the caller gets the same failure as a wrong password, whichever bucket tripped | None | `core/auth/login.ts` (`authenticateCredentials`) |

`Retry-After` is the whole number of seconds until the current window ends, never less than 1 (`core/gateway/rate-limit.ts:74`). `X-RateLimit-Reset` is the epoch second when the window ends (`core/gateway/rate-limit.ts:73`). `Retry-After` is added only when the request was refused (`core/gateway/rate-limit.ts:108`), while the `X-RateLimit-*` set is also sent on an inbound response that was admitted. On an admitted inbound call the headers report the tightest bucket the request consumed (`src/app/api/inbound/[systemCode]/[endpoint]/route.ts:312-319`). The admin API sends the `X-RateLimit-*` headers only on a 429 raised by the per-IP or per-user limiter (`core/http/with-admin.ts:138-140`).

The admin HTTP client surfaces `Retry-After` as `retryAfterSec` on the thrown error, as described in [security.md](security.md#admin-rate-limit).

## Exports (P10a)

The export budget (`admin:export:<user id>`, 20 per 600,000 ms) is spent before the read, so a refused or failed attempt is counted unless it is refunded. What refunds and what does not:

| Outcome | Budget unit |
|---|---|
| File built and sent | Spent |
| Any failure before a file exists (read error, claim failure, all build slots busy with 503) | Refunded |
| 413 `PAYLOAD_TOO_LARGE` (a file over 4,000,000 bytes, or over 40,000,000 characters of cell text) | Spent, NOT refunded |

The 413 is deliberately not refunded. The read and the build already ran, so refunding it would let a caller repeat an oversized build at no cost; with no refund, repeated oversize requests run into the 20 per window budget and then get 429. The P10a spec first said a 413 refunds. The shipped behaviour differs on purpose, and `test/p10a/export-guard.test.ts` pins it.

## Login throttle

Sign-in uses three buckets in 15 minute windows: per address (50, `LOGIN_IP_LIMIT`), per email and address pair (10, `LOGIN_PAIR_LIMIT`), and per email across all addresses (30, `LOGIN_EMAIL_CEILING`). The address in the first two keys is the IPv4 address, or the IPv6 `/64` prefix (one host normally holds a whole `/64`); an IPv4-mapped IPv6 address counts as IPv4. The pair and email keys are hashes of the normalised email (trimmed, lower case) and that address, so no email or address text is stored in them. Over any limit the caller gets the same failure as a wrong password, so a throttled caller learns nothing about which accounts exist or which bucket tripped.

The order matters. The address bucket is counted first, then the pair bucket, each on every attempt and before the password is checked, and the first refusal ends the call. The email ceiling is a hard cap: it is charged atomically (one `consumeRateLimit` statement) before the password check, and an attempt over 30 is refused with no password work, so a burst of concurrent attempts cannot run more than 30 checks per window. A correct password gives its charge back (`refundRateLimit`, the same window, never below 0), so what stays counted is the failed checks (a wrong password, an unknown user, a disabled account) and the refused attempts. An attempt refused by the address or pair bucket never reaches the ceiling and is never refunded. The audit row `auth.login_throttled` is written once per bucket per window, with `scope` of `ip`, `pair` or `email`: the charge that first goes over a limit (count equal to the limit plus 1) writes the row, so a flood of refused attempts adds no row.

Known-good marker. After a successful login the pair (normalised email, address) is remembered for 30 days in the `app_setting` table (key `login:known:<hash>`; the value holds only an expiry, so no email text and no address is stored; never for the unknown client). While the marker is valid, that pair skips the email ceiling (no charge, no refusal), but the pair limit of 10 and the address limit of 50 still apply. Each success refreshes the 30 days, and the platform tick deletes expired markers (`pruneExpiredLoginMarkers`).

The trade-off is deliberate. The tight 10 is scoped to the pair, so someone on another address cannot trip a user's own pair bucket with a few bad guesses. In return a distributed attacker gets at most 30 password guesses per 15 minutes per account (instead of 10), and a distributed lockout needs 30 failed attempts, about 3 addresses at the pair limit of 10, after which every address is refused for that account until the window ends. One address cannot do it alone, because its refused attempts never reach the ceiling. The residual is honest: 30 failed attempts from addresses the account has not logged in from still lock out every unknown address for that account until the window ends, and an attacker can repeat that each window. A pair that logged in successfully in the last 30 days still gets in, so the owner is not locked out of the address they use. The client address comes from `clientIp` (see "Where the client address comes from" below), so set `TRUSTED_PROXY_CIDRS` when self-hosting.

## Fixed window, not sliding

Each key has one counter per window. The window start is the current time rounded down to the window length (`core/gateway/rate-limit.ts:72`), and each check is one atomic insert-or-increment statement (`core/gateway/rate-limit.ts:76-83`). When the window rolls over, the count starts again at 1.

The consequence is a known limit: a burst that straddles a window boundary can pass up to twice the limit within a few seconds (a full allowance at the end of one window and another at the start of the next). Size per-system and per-endpoint limits with that in mind. The in-browser demo uses a sliding window instead (see the playground and storage notes in [security.md](security.md)), so the demo can differ from the server at a boundary.

## A burst inside the limit can still exhaust the database

A limit caps how many requests are admitted per window, not how many run at once. In a live check on 2026-11-16, 130 concurrent admin reads by one user against the live deployment (free database tier) gave 10 refusals with `429` and `Retry-After` as designed, but 16 of the admitted requests failed with `500` because the database ran out of memory (SQLSTATE 53200). The per-user admin limit of 120 per minute therefore does not protect a small database from one user's concurrent burst.

Such a failure now answers `503` with `Retry-After: 5`, not `500`. A short-lived database failure (SQLSTATE 53000, 53200, 53300, 53400, 57P01, 57P02, 57P03, class 08, or a dropped or timed-out connection) is detected by `isTransientDbError` (`core/services/errors.ts:48-63`) and answered as `UNAVAILABLE` on the admin API (`core/http/with-admin.ts:197-204`, `src/admin-api/contract.ts:99`) and as `{"error":"UNAVAILABLE"}` on the inbound gateway (`src/app/api/inbound/[systemCode]/[endpoint]/route.ts:627-635`). The inbound `503` is given only until the job row is written; after that a failure stays `500`, because the write may have committed and a retry of a call without an `Idempotency-Key` could duplicate it (`src/app/api/inbound/[systemCode]/[endpoint]/route.ts:166-172`). The console shows "The service is busy" and does not retry a write by itself (`src/features/shared/ui.tsx:33`). Each instance waits at most 10 seconds for a database client, so an exhausted pool fails as a transient error instead of hanging (`core/db.ts:17-21`). This bounds the damage; it does not raise the capacity of a small database.

Once the functions ran next to the database (`vercel.json`, see `docs/deployment.md`), each request held a connection for milliseconds instead of seconds, and the same burst of 130 on 2026-11-16 gave 120 responses of `200` and 10 of `429` with `Retry-After`, with no `500` and no `503`. A larger burst can still exhaust a small database; it then answers `503`.

## Fails open on a store error

If the database cannot be reached, `consumeRateLimit` logs one warning and admits the request (`core/gateway/rate-limit.ts:94-97`). No rate-limit headers are sent in that case (`core/gateway/rate-limit.ts:102`), and the inbound route ignores a failed-open result when it picks the bucket to report (`src/app/api/inbound/[systemCode]/[endpoint]/route.ts:316-317`).

This is a documented, deliberate limit: a limiter outage must not become a gateway outage or lock administrators out (`core/gateway/rate-limit.ts:9-13`). The cost is brief over-admission while the store is down. Because the login throttle uses the same function, it fails open too.

### Where the client address comes from

The per-IP limits are only as sound as the client address (`clientIp` in `core/gateway/rate-limit.ts`, with the CIDR parsing and the walk in `core/pure/cidr.ts`). Every candidate must parse as an IP, otherwise the address is `unknown` and shares one bucket. The order:

- On Vercel (`VERCEL=1`, set on every deployment): `x-vercel-forwarded-for`, then `x-forwarded-for` (the walk below when `TRUSTED_PROXY_CIDRS` is set, else the first entry). `x-real-ip` is not read on Vercel. The vercel header is ignored elsewhere, because any client can send it.
- Self-hosted with `TRUSTED_PROXY_CIDRS` set to your own proxy addresses: `x-forwarded-for` is walked from the right, skipping entries inside the list. The first other valid address is the client, so a forged leftmost entry cannot choose a bucket; if every entry is listed the leftmost is used; a non-address entry stops the walk (`unknown`); at most 32 entries are examined, so a longer chain of trusted hops is `unknown`. `x-real-ip` is ignored. A list entry with prefix 0 (`0.0.0.0/0`, `::/0`, `::ffff:0:0/96`) is refused as malformed, because it would trust every host.
- Self-hosted with it set but holding no valid entry (a typo, a wrong separator, only `/0`): the app fails closed. It trusts no proxy, so the client is the rightmost `x-forwarded-for` entry (the one your own proxy appended), never `x-real-ip` and never the forgeable first entry. It logs one `console.error` per process and still starts. Fix the value; the rightmost entry is only right when the nearest proxy appends the peer address.
- Self-hosted with it unset or empty (the default): `x-real-ip`, then the first `x-forwarded-for` entry. This is forgeable unless your reverse proxy overwrites both headers; a host that passes client-supplied headers through lets a caller pick its own bucket. Set `TRUSTED_PROXY_CIDRS` to close that.

An entry that carries a port or brackets (`1.2.3.4:8080`, `[2001:db8::1]:443`, `[2001:db8::1]`) is read down to its address first. The result is always the canonical address built from the parsed bytes: an IPv4-mapped IPv6 address becomes IPv4 (`::ffff:1.2.3.4` is `1.2.3.4`), and IPv6 is lower case and zero-compressed (RFC 5952), so one client is one key however it is spelled. The login throttle, the inbound per-IP limiter and the admin per-IP limiter then key IPv6 by its `/64` prefix (`bucketAddress`), so one host cannot pick a new bucket by changing the low 64 bits of its address; an IPv4 address keeps its own bucket. A shared `/64` (an office or a cloud subnet) shares one budget, as an IPv4 NAT does. The proxy must send `x-forwarded-for` with a bare client address; an empty or unusable value puts every login into the shared `unknown` bucket (one 50 per 15 minutes bucket for all users, a self-inflicted outage).

## Not a limiter

`MANUAL_RUN_WINDOW_MS` (`core/services/schedules.ts:39`) is not a rate limiter and does not use `rate_limit_bucket`. It is a 10 second guard on one schedule: a second manual run of the same schedule inside the window is refused, decided by a compare-and-swap on `last_manual_at` in the same transaction as the job insert (`core/services/schedules.ts:278-306`). It protects a schedule from a double click, not the platform from load.

## Monitoring

The Rate limits page in the console shows the current window's gateway buckets and the 429 responses of the last hour. See [security.md](security.md#rate-limit-monitor).

## Related

- [security.md](security.md): why each limit exists and the threat model.
- [deployment.md](deployment.md): the environment variables that tune these limits.
- The testing guide (in the source repository): load testing the gateway limits with k6.
