# Technical FSD — Manual add and camera scanner

**Manual add: released (`main` 34cf0b6). Camera scanner: IN PROGRESS — NOT YET RELEASED.** Nothing on this page describes scanner implementation; the pinned source contains no scanner screens or helpers. Business view: [[Module-Add-Scanner]].

## Manual add (released)
A user searches the catalog ([[Tech-Module-Catalog]]), picks a printing, sets copies, finish and condition, and confirms. The server checks the binder belongs to the user and that the printing exists, then adds the copies; if the same owner, binder, printing, finish, condition and language row already exists the copies are added to it (`merged = 1`).

## API contracts (released routes used by manual add)
The only write route is `POST /api/library/add`. Its full contract is listed with the other collection routes in [[Tech-Module-Library]]; the search route is in [[Tech-Module-Catalog]].

- `POST /api/library/add` — session; body scryfall_id, binder_id, quantity (1 to 9999, default 1), foil (normal, foil, etched), condition (M, NM, LP, MP, HP, DMG); answers ok, inserted, merged, card_name. Errors 400 (field checks), 401, 404 (binder or printing), 500 (database message, for example the 9999 limit). Caller code: `nextjs/src/components/AddCardModal.js:650`. Service-role RPC: `import_library_cards` (service only in the final chain).
- There is no request idempotency key, so a repeated request adds the copies again (CONFIRMED `nextjs/src/app/api/library/add/route.js:83-94`).
- There is no batch route in the released version: `POST /api/library/add/batch` does not exist at this revision (CONFIRMED; see the route list in [[Tech-API-Reference]]).

## Camera scanner — in progress / not yet released (business level only)
Intended experience, as recorded in earlier project notes and carried forward as **INFERRED** (not verifiable from the released source):
1. Scan a card with the phone or computer camera.
2. Add the recognised card to a temporary shelf.
3. Review the shelf, then confirm the selected cards in one batch.
4. Image-first matching is planned; manual search stays available as the fallback.

Scanner work is tracked separately by the project. Its review and acceptance status is **UNKNOWN** in this release, and nothing here claims it is merged, accepted or fixed.

## Data and constraints
Manual add writes `library_cards` through `import_library_cards`. The table `card_hashes` (printing id text, 64-bit perceptual hash, image address) exists in the released schema with read access for anonymous and signed-in roles and no write policy, but no released route or screen reads or writes it (CONFIRMED by search; see [[Tech-Data-Dictionary]]).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Binder not owned | 404 Binder not found | CONFIRMED `nextjs/src/app/api/library/add/route.js:54-64` |
| Printing missing from the catalog | 404 Card not found in catalog | CONFIRMED `nextjs/src/app/api/library/add/route.js:66-75` |
| Quantity not a number | Treated as 1; larger than 9999 is cut to 9999 | CONFIRMED `nextjs/src/app/api/library/add/route.js:50` |
| Existing row for the same key | Copies added to it; a total above 9999 fails the database check (500) | CONFIRMED / INFERRED outcome |
| Same request sent twice | Copies added twice | CONFIRMED (no idempotency key) |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Manual add from the library | `LibraryView` → `AddCardModal` | `GET /api/catalog/search`, `POST /api/library/add` | `card_index`, `binders`, RPC `import_library_cards` | `nextjs/scripts/phase30-test-add-card-overhaul.mjs`, `nextjs/scripts/phase40-test-rpc-execute.mjs` |
| Camera scanner | not in the released source | not in the released source | `card_hashes` table exists but is unused | none in the released source |

## Known gaps
- Everything about the scanner is UNKNOWN for the released version except that it is absent.
- Manual add reports database messages directly on failure and has no retry protection.

Related: [[Tech-Module-Library]], [[Tech-Module-Import]], [[Business-Requirements-Breakdown]].

## Sources
- `nextjs/src/app/api/library/add/route.js:15-102`
- `nextjs/src/components/AddCardModal.js:650`
- `supabase/migrations/20260101000000_dbb_baseline.sql:682-703`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:34-35`
- `nextjs/src/components/LibraryView.js:189`
