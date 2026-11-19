# Technical FSD — Collection-file import

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Import]].

## Purpose and user-facing behaviour
Upload a ManaBox collection CSV and name a new binder. Rows are parsed, merged by printing, finish and condition, and written in chunks. The result lists how many rows were added, merged and skipped (with a reason per skipped row).

## Components and libraries
- Screen: `nextjs/src/app/import/page.js` (a protected screen).
- Component: `nextjs/src/components/ImportWizard.js`.
- Parser: `nextjs/src/lib/manabox.js` (`parseRow`, `aggregateRows`).
- Maximum request time is 60 seconds (`maxDuration`), file size 5 MiB.

## API contracts
#### `POST /api/import/manabox`
**Who can call:** session (middleware redirects anonymous callers). **Evidence:** CONFIRMED.

**Request**
- `body`: multipart form: file (CSV, at most 5242880 bytes), binderName (string, required); binder_id is rejected
- `csv_columns`: Scryfall ID (required, UUID shape), Name, Set code, Collector number, Quantity (1..9999, default 1), Foil (normal|foil|etched), Condition (mapped to M/NM/LP/MP/HP/DMG, default NM), Purchase price, Purchase price currency, Added
- `processing`: rows aggregate by printing+finish+condition; unknown printings are looked up in batches of 75 with a 100 ms pause; library writes go in chunks of 500; maximum duration 60 seconds

**Response**
- `200`:
  - `inserted`: integer
  - `merged`: integer
  - `skipped`:
    - item:
      - `line`: integer|null
      - `name`: string
      - `set_code`: string
      - `reason`: string
  - `binderId`: uuid
  - `binderName`: string

| Status | Code or message | When |
|---|---|---|
| 307 | redirect to /login | middleware: unauthenticated callers on the protected prefix /api/import are redirected before the handler runs. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid form data | not multipart. |
| 400 | Imports must go into a new binder | binder_id supplied. |
| 400 | No file uploaded | file absent or a string. |
| 400 | Binder name is required | blank binderName. |
| 413 | File too large (max 5 MB) | over 5 MiB. |
| 400 | CSV parse error: <message> | unparseable CSV. |
| 500 | Failed to create binder: <message> | binder insert failed. |

**Effective permissions:** Session user; the handler uses the privileged client for the binder insert, catalog lookups/upserts and the import RPC (service-only in the final chain). The new binder always belongs to the caller.

**Depends on:** binders (privileged insert); card_index (select, upsert of newly resolved printings); RPC import_library_cards (chunks of 500); external public card API (collection lookup)

**Known gaps:**
- A failed chunk is logged and skipped but the response is still 200 with partial counts; there is no whole-file rollback.
- The new binder is created first and remains (possibly empty) if nothing imports.
- Newly resolved printings are stored without image_uris or finishes.

**Sources:** `nextjs/src/app/api/import/manabox/route.js:25`, `nextjs/src/app/api/import/manabox/route.js:39-76`, `nextjs/src/app/api/import/manabox/route.js:79-153`, `nextjs/src/app/api/import/manabox/route.js:166-199`, `nextjs/src/lib/manabox.js:19-66`, `nextjs/src/middleware.js:27-38`

## Data, constraints and dependencies
- Writes: a new `binders` row (privileged client), `card_index` rows for printings not yet known (looked up from the public card collection API in batches of 75), and `library_cards` through the service-only function `import_library_cards` in chunks of 500.
- The function checks the binder belongs to the user and merges into existing rows by adding quantity (`supabase/migrations/20260101000000_dbb_baseline.sql:548-601`).
- CSV text is handled in memory only; nothing in the route stores the file.

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Anonymous caller | Middleware redirects to login (HTML redirect, not JSON) | CONFIRMED `nextjs/src/middleware.js:27-38` |
| `binder_id` supplied | 400 Imports must go into a new binder | CONFIRMED `nextjs/src/app/api/import/manabox/route.js:43-45` |
| File missing, or blank binder name | 400 | CONFIRMED `nextjs/src/app/api/import/manabox/route.js:47-53` |
| File over 5 MiB | 413 | CONFIRMED `nextjs/src/app/api/import/manabox/route.js:55-58` |
| Scryfall id missing or malformed | Row skipped with reason | CONFIRMED `nextjs/src/lib/manabox.js:19-30` |
| Condition word not recognised | Stored as NM | CONFIRMED `nextjs/src/lib/manabox.js:1-9,40` |
| Printing not found upstream | Row skipped as Not found on Scryfall | CONFIRMED `nextjs/src/app/api/import/manabox/route.js:155-160` |
| A chunk write fails | Logged and skipped; response is still 200 with partial counts | CONFIRMED `nextjs/src/app/api/import/manabox/route.js:183-186` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Import wizard | `app/import/page.js` → `ImportWizard` | `POST /api/import/manabox` | `binders`, `card_index`, RPC `import_library_cards` | parser tests `nextjs/scripts/test-manabox-parse.js` and `nextjs/scripts/test-import-direct.js`; no test mentions the route itself |

## Test coverage
Presence only (CONFIRMED): `nextjs/scripts/test-manabox-parse.js`, `nextjs/scripts/test-import-direct.js`, `nextjs/scripts/regression-suite.mjs`.

## Known gaps
- No whole-file rollback; partial success is reported as success (CONFIRMED).
- The new binder is created before any row is processed and stays even if nothing imports (CONFIRMED).
- Newly resolved printings are stored without image addresses or finishes (CONFIRMED column list at `nextjs/src/app/api/import/manabox/route.js:134-148`), which affects later image display (INFERRED).
- Importing the same file twice creates two binders that each hold the full set of copies (CONFIRMED: every import creates a fresh binder).

Related: [[Tech-Module-Library]], [[Tech-API-Reference]], [[Business-Requirements-Support]].

## Sources
- `nextjs/src/app/api/import/manabox/route.js:25`
- `nextjs/src/app/api/import/manabox/route.js:39-76`
- `nextjs/src/app/api/import/manabox/route.js:79-153`
- `nextjs/src/app/api/import/manabox/route.js:166-199`
- `nextjs/src/lib/manabox.js:19-66`
- `nextjs/src/middleware.js:27-38`
- `nextjs/src/lib/manabox.js:1-85`
- `supabase/migrations/20260101000000_dbb_baseline.sql:548-605`
- `nextjs/src/components/ImportWizard.js`
