# Technical FSD — Catalog refresh, expiry and operator support

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Operations]].

## Purpose and user-facing behaviour
Operators keep reference data and prices usable, expire offers on time and check that the service and its database answer. There is no administrator screen; support is by scripts and two routes.

## Components and libraries
- Routes: `nextjs/src/app/api/health/route.js`, `nextjs/src/app/api/maintenance/phase45c-expiry/route.js`.
- Operator scripts (not HTTP): `nextjs/scripts/import-catalog.mjs` (catalog importer), `scripts/build-price-cache.js` (price cache builder; see `scripts/README-price-pipeline.md`), `scripts/expire-listings.sh` and `scripts/expire-claim-sales.sh` (older sweeps that mark expired rows through the REST interface with the privileged key).
- Deployment settings: `vercel.json` (build commands and per-branch deployment switches; no `crons` entry at this revision).

## API contracts
#### `GET /api/health`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `query`: none read

**Response**
- `200`:
  - `status`: "ok"
  - `cards`: integer|null (length of the returned array of available legacy cards)
  - `timestamp`: ISO string
- `headers`: Cache-Control: no-cache, no-store, must-revalidate

| Status | Code or message | When |
|---|---|---|
| 500 | Missing Supabase env vars | either public Supabase configuration value is absent (body status "error"). |
| upstream status | Supabase returned <status> | first request to the legacy cards table was not OK; body carries details = first 200 characters of the upstream body. |
| 500 | error.message | thrown network or parse error; message text is returned. |

**Effective permissions:** Public; uses the anonymous key against the REST interface for table cards. The released migration chain defines no cards table (the baseline calls it a retired schema), so the live result depends on the hosted database.

**Depends on:** Legacy table "cards" (columns id, is_available) read anonymously through the REST interface; NOT defined by any migration in the released chain (UNKNOWN in the live database).

**Known gaps:**
- Reads the legacy cards table, so on the released schema a 404-class upstream failure is expected (INFERRED; live database UNKNOWN).
- The cards value is the array length, not an exact count, and is bounded by the platform row cap.
- Error responses can include upstream body text (privacy gap).

**Sources:** `nextjs/src/app/api/health/route.js:9`, `nextjs/src/app/api/health/route.js:22-33`, `nextjs/src/app/api/health/route.js:51-69`, `supabase/migrations/20260101000000_dbb_baseline.sql:8-10`

#### `GET /api/maintenance/phase45c-expiry`
**Who can call:** scheduler bearer secret. **Evidence:** CONFIRMED.

**Request**
- `headers`:
  - `Authorization`: "Bearer <scheduler secret>" must equal the server environment value

**Response**
- `200`:
  - `ok`: True
  - `expired`: integer count handled by the sweep (bounded to 200 per call)
- `headers`: Cache-Control: private, no-store, max-age=0

| Status | Code or message | When |
|---|---|---|
| 401 | MAINTENANCE_UNAUTHORIZED | secret unset or header mismatch. |
| 503 | EXPIRY_SWEEP_UNAVAILABLE | function error. |

**Effective permissions:** Not a user route: only a caller presenting the configured scheduler secret passes (the comparison is a plain string match). The sweep itself is the service-only phase45c_reconcile_expired_listings.

**Depends on:** RPC phase45c_reconcile_expired_listings (claim_sales, listings, marketplace_card_reservations)

**Known gaps:**
- vercel.json at the pinned revision defines no cron entries, so nothing in the repository schedules this sweep (the file comment says hourly). The only scheduled change after this revision is the daily keep-alive on /api/health (per project record).
- No code anywhere calls settle_expired_auctions; auctions settle lazily when someone bids, buys out or claims.

**Sources:** `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:10`, `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:11-15`, `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:20-29`, `vercel.json:1-17`

## Data, constraints and dependencies
- The expiry sweep calls `phase45c_reconcile_expired_listings(limit)` (limit 1 to 1000; the route uses 200). It expires due Claim Sales through the shared lock helper and then due single listings, deleting their reservation rows (`supabase/migrations/20260726000000_phase45c_cart_hardening.sql:178-214`).
- Buyer cart reads run the same sweep first (see [[Tech-Module-Cart-Checkout]]), so expiry also happens opportunistically.
- Auctions have their own function `settle_expired_auctions` that nothing calls; auctions settle lazily ([[Tech-Module-Auctions]]).
- No `catalog_state`, staging table or atomic publish exists in the released chain; the importer script is the only catalog writer in the repository.

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Maintenance call with the wrong or missing bearer value | 401, no sweep | CONFIRMED `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:11-15` |
| Maintenance call, sweep error | 503 | CONFIRMED `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:21-26` |
| Health call, legacy `cards` table absent | Upstream error status relayed (INFERRED; the released migrations define no such table) | CONFIRMED read path `nextjs/src/app/api/health/route.js:22-46` |
| Health call, configuration missing | 500 | CONFIRMED `nextjs/src/app/api/health/route.js:13-18` |
| Scheduler | None defined in `vercel.json` at this revision | CONFIRMED `vercel.json:1-17` |
| Daily keep-alive on `/api/health` at 03:00 UTC | Added after this revision per the project record; not present in the pinned source | UNKNOWN in source, accepted as a stated fact |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Health check and keep-alive | none (called by a scheduler or an operator) | `GET /api/health` | legacy `cards` read through REST | `nextjs/scripts/regression-suite.mjs` mentions the route |
| Expiry sweep | none (scheduler) | `GET /api/maintenance/phase45c-expiry` | RPC `phase45c_reconcile_expired_listings` | `nextjs/scripts/phase45c-test-cart-hardening-repair.mjs`, `supabase/tests/phase45c_cart_hardening.sql` |
| Catalog and price refresh | operator scripts | none | `card_index`, price cache object | `nextjs/scripts/regression-suite.mjs` (catalog lookups) |

## Test coverage
Presence only (CONFIRMED): the files above and `nextjs/scripts/deploy-smoke.sh`. No test asserts the health route against the released schema.

## Known gaps
- `/api/health` still reads the retired `cards` table, so its "ok" depends on the hosted database containing a table that the released migrations do not create (INFERRED; hosted state UNKNOWN). The keep-alive's value as a database probe is therefore uncertain.
- Nothing in the repository schedules the expiry sweep; the route comment says hourly, but `vercel.json` has no cron (CONFIRMED).
- Backups, restore drills, alert delivery, price freshness and operator roles are UNKNOWN.
- The older shell sweeps hold a privileged key in their environment by design; they are not used by any route.

Related: [[Tech-Operations]], [[Tech-Data-Model]], [[Business-Requirements-Support]].

## Sources
- `nextjs/src/app/api/health/route.js:9`
- `nextjs/src/app/api/health/route.js:22-33`
- `nextjs/src/app/api/health/route.js:51-69`
- `supabase/migrations/20260101000000_dbb_baseline.sql:8-10`
- `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:10`
- `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:11-15`
- `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:20-29`
- `vercel.json:1-17`
- `vercel.json:1-17`
- `scripts/expire-listings.sh:28-37`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:178-214`
- `supabase/migrations/20260101000000_dbb_baseline.sql:8-10`
