# Technical FSD — Collection, binders and selection

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Library]].

## Purpose and user-facing behaviour
Browse an owned collection, move between binders, filter and sort, edit copies, finish and condition, star cards and run explicit bulk actions (star, unstar, move, delete, list for sale). "Select all" means every matching row, not only the tiles already loaded.

## Components and libraries
- Screens: `nextjs/src/app/library/page.js`, `nextjs/src/app/binders/page.js`, `nextjs/src/app/binders/[id]/page.js`.
- Components: `nextjs/src/components/LibraryWithRail.js`, `nextjs/src/components/LibraryView.js`, `nextjs/src/components/LibraryCard.js`, `nextjs/src/components/BinderRail.js`, `nextjs/src/components/BinderPicker.js`, `nextjs/src/components/CardDetailModal.js`, `nextjs/src/components/AdvancedSearchPanel.js`, `nextjs/src/components/FilterSheet.js`.
- Libraries: `nextjs/src/lib/libraryQueries.js`, `nextjs/src/lib/librarySearchState.js`, `nextjs/src/lib/postgrestBatch.js` (batches of 100 ids, pages of 1000 rows, at most 10000 ids).

## API contracts
#### `GET /api/binders`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `binders`:
    - item:
      - `id`: uuid
      - `name`: string
      - `is_default`: boolean
      - `created_at`: ISO string
      - `card_count`: integer (exact count per binder)

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 500 | database message | binder list failed. |

**Effective permissions:** Session user; own binders and own library rows under RLS.

**Depends on:** binders (select); library_cards (one head-count query per binder)

**Sources:** `nextjs/src/app/api/binders/route.js:29`, `nextjs/src/app/api/binders/route.js:37-66`

#### `POST /api/binders`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `name`: string, trimmed, 1..60 characters

**Response**
- `201`:
  - `binder`:
    - `id`: uuid
    - `user_id`: uuid
    - `name`: string
    - `description`: null
    - `is_default`: False
    - `created_at`: ISO string

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Name must be 1-60 characters | empty or longer than 60. |
| 500 | database message | insert failed. |

**Effective permissions:** Session user; RLS "own binders" (for all, using and check on user_id).

**Depends on:** binders (insert)

**Known gaps:**
- Invalid JSON is not caught; names are not unique per owner.

**Sources:** `nextjs/src/app/api/binders/route.js:4`, `nextjs/src/app/api/binders/route.js:9-26`, `supabase/migrations/20260101000000_dbb_baseline.sql:159-160`

#### `PATCH /api/binders/[id]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: binder id
- `body`:
  - `name`: string, trimmed, 1..60

**Response**
- `200`:
  - `binder`: the updated binder row

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Name must be 1-60 characters | invalid name. |
| 500 | database message | update failed, including no matching row (single() error). |

**Effective permissions:** Session user; RLS "own binders" plus explicit user_id filter.

**Depends on:** binders (update)

**Known gaps:**
- The 404 branch is unreachable because the single() error is returned as 500 first (CONFIRMED code order).

**Sources:** `nextjs/src/app/api/binders/[id]/route.js:4`, `nextjs/src/app/api/binders/[id]/route.js:9-29`

#### `DELETE /api/binders/[id]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: binder id

**Response**
- `200`:
  - `success`: True

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 404 | Not found | not an owned binder. |
| 400 | Cannot delete the default binder | is_default binder. |
| 500 | database message | delete failed (cards in the binder cascade and may be blocked by the reserved-stock guard). |

**Effective permissions:** Session user; RLS "own binders".

**Depends on:** binders (select, delete); cascade: library_cards -> listings, card_photos, fb_export_snapshots; trigger phase45c_card_inventory_guard

**Known gaps:**
- Deleting a binder deletes every card row in it (cascade).

**Sources:** `nextjs/src/app/api/binders/[id]/route.js:32`, `nextjs/src/app/api/binders/[id]/route.js:37-61`, `supabase/migrations/20260101000000_dbb_baseline.sql:92-94`

#### `POST /api/binders/merge`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `source_id`: binder id, required
  - `target_id`: binder id, required, different from source

**Response**
- `200`:
  - `success`: True
  - `moved`: integer number of card rows read for the move

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | source_id and target_id are required | either missing. |
| 400 | Cannot merge a binder into itself | same ids. |
| 404 | Source binder not found | not owned. |
| 404 | Target binder not found | not owned. |
| 500 | Failed to fetch cards: <message> | privileged read failed. |
| 500 | Failed to move cards: <message> | move_library_cards failed. |
| 500 | Failed to delete source binder: <message> | binder delete failed. |

**Effective permissions:** Session user; both binders checked under RLS; the card read and the move use the privileged client and the service-only move_library_cards (destination-owner guard); the source binder is then deleted under RLS.

**Depends on:** binders (select, delete); library_cards (privileged select of up to 50000 ids); RPC move_library_cards

**Known gaps:**
- The card read asks for up to 50000 rows, but the local API configuration caps responses at 1000 rows (hosted value UNKNOWN). If the cap applies, rows beyond it are not moved and are deleted with the source binder (INFERRED data-loss risk).

**Sources:** `nextjs/src/app/api/binders/merge/route.js:12`, `nextjs/src/app/api/binders/merge/route.js:28-72`, `nextjs/src/app/api/binders/merge/route.js:75-85`, `supabase/config.toml:11`

#### `GET /api/library`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `page`: integer >= 1
  - `sort`: newest|name|set|cmc_low|cmc_high|rarity_low|rarity_high|price_high|price_low (unknown becomes newest)
  - `q`: name substring
  - `binder_id`: binder id
  - `colors`: letters, each one character
  - `color_mode`: "or" (default) or "and"
  - `type_line`: substring
  - `cmc_min`: number
  - `cmc_max`: number
  - `rarity`: comma list
  - `foil`: all|normal|foil|etched
  - `starred`: "1"
  - `set`: set code
  - `ids_only`: "true" returns only identifiers
- `page_size`: 48

**Response**
- `200`:
  - `cards`: array of library rows each with card_index object
  - `total`: integer
  - `page`: integer
  - `hasMore`: boolean
- `200_ids_only`:
  - `ids`: array of library row ids
  - `total`: integer

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 500 | Failed to load library | query error. |
| 500 | Failed to load IDs | ids_only query error. |

**Effective permissions:** Session user only; rows are scoped by an explicit user_id filter and by RLS "own library".

**Depends on:** library_cards (select, own rows); card_index (inner join)

**Sources:** `nextjs/src/app/api/library/route.js:5`, `nextjs/src/app/api/library/route.js:30-56`, `nextjs/src/lib/libraryQueries.js:105-169`, `nextjs/src/lib/libraryQueries.js:176-196`

#### `PATCH /api/library/[id]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: library row id
- `body`:
  - `quantity`: integer 1..9999 (enforced by the database)
  - `condition`: M|NM|LP|MP|HP|DMG
  - `foil`: normal|foil|etched
  - `starred`: boolean
  - `rule`: other keys are ignored; at least one allowed key is required; values are not validated by the route

**Response**
- `200`:
  - `card`: the updated library row

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | No valid fields to update | none of the four allowed keys present. |
| 404 | Not found | quantity change on a row the caller does not own. |
| 409 | Cannot reduce quantity ... Unlist or reduce the listing first. | active unexpired listing offers more copies than the new quantity (body also has listing_id, listed_quantity). |
| 503 | Oversell check failed - database error. Please try again. | listing guard query failed. |
| 500 | database message | constraint violation, reserved-stock guard (RESERVATION_DRIFT) or other update error. |

**Effective permissions:** Session user. Quantity changes are ownership-checked then guarded by a privileged listing read. condition/foil changes call update_library_card_and_invalidate_export (service role only); star/quantity use the session client under RLS "own library".

**Depends on:** library_cards (update); listings (privileged select of active offers); RPC update_library_card_and_invalidate_export; trigger phase45c_card_inventory_guard; trigger invalidate_fb_export_snapshot_on_card_details_change

**Known gaps:**
- The 404 branch after the update is unreachable for the direct-update path because single() raises an error first (INFERRED outcome: 500).
- Invalid values reach the database and return its message (privacy gap).
- Invalid JSON is not caught.

**Sources:** `nextjs/src/app/api/library/[id]/route.js:100`, `nextjs/src/app/api/library/[id]/route.js:105-134`, `nextjs/src/app/api/library/[id]/route.js:136-153`, `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:42-43`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:890-908`

#### `DELETE /api/library/[id]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: library row id

**Response**
- `200`:
  - `success`: True
  - `photo_cleanup_pending`: boolean (true if stored photo cleanup failed)

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 404 | Not found | row not owned by the caller. |
| 409 | Cannot delete card with active listings. Remove the listing first. | an active listing row exists. |
| 500 | database message | delete failed, for example the reserved-stock guard. |

**Effective permissions:** Session user; ownership checked under RLS, listing check and photo cleanup use the privileged client, the delete runs under RLS.

**Depends on:** library_cards (delete); listings (privileged select); storage bucket card-photos (list/remove under <user>/<card>/); cascades: listings, card_photos, fb_export_snapshots; trigger phase45c_card_inventory_guard

**Sources:** `nextjs/src/app/api/library/[id]/route.js:156`, `nextjs/src/app/api/library/[id]/route.js:161-200`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:896-898`

#### `POST /api/library/add`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `scryfall_id`: string, required
  - `binder_id`: string, required
  - `quantity`: integer, default 1, clamped to 1..9999 (non-numeric becomes 1)
  - `foil`: "normal"|"foil"|"etched", default "normal"
  - `condition`: "M"|"NM"|"LP"|"MP"|"HP"|"DMG", default "NM"
- `fixed`: language "en", date_added = now

**Response**
- `200`:
  - `ok`: True
  - `inserted`: integer
  - `merged`: integer
  - `card_name`: string
- `note`: an existing row for the same owner/binder/printing/finish/condition/language gains copies (merged = 1)

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | scryfall_id is required | missing or not a string. |
| 400 | binder_id is required | missing or not a string. |
| 400 | foil must be one of normal, foil, etched | bad finish. |
| 400 | condition must be one of M, NM, LP, MP, HP, DMG | bad condition. |
| 404 | Binder not found | binder does not belong to the caller. |
| 404 | Card not found in catalog | printing absent from card_index. |
| 500 | database message | import_library_cards error, for example the 9999 copy limit. |

**Effective permissions:** Session user; the checks and the write use the privileged server client. The write goes through import_library_cards, executable only by the service role in the final chain, which re-checks binder ownership.

**Depends on:** binders (select by id and owner); card_index (select); RPC import_library_cards (insert/merge library_cards)

**Known gaps:**
- There is no request idempotency key: a retried request adds the copies again.

**Sources:** `nextjs/src/app/api/library/add/route.js:15`, `nextjs/src/app/api/library/add/route.js:37-50`, `nextjs/src/app/api/library/add/route.js:54-102`, `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:34-35`

#### `PATCH /api/library/bulk`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `ids`: non-empty array
  - `action`: "star"|"unstar"|"move"
  - `binder_id`: required for move
- `validation`: star/unstar: every id must be a UUID string, duplicates removed, at most 10000 unique; move: ids are passed unvalidated to the database

**Response**
- `200_star`:
  - `success`: True
- `200_move`:
  - `success`: True
  - `moved`: integer

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | ids required | ids missing or empty. |
| 400 | ids must contain valid UUIDs | star/unstar validation failed. |
| 400 | binder_id required for move | move without binder. |
| 404 | Binder not found | target binder not owned by the caller. |
| 400 | Invalid action | action not recognised. |
| 500 | database message plus processed count (star/unstar) | a batch failed after earlier batches were applied. |

**Effective permissions:** Session user. Star/unstar run under RLS in batches of 100. Move validates the destination binder with the session client, then calls move_library_cards with the service role (service-only in the final chain); the function repeats the destination-owner check and raises 42501 if it fails.

**Depends on:** library_cards (update starred in batches of 100); binders (select); RPC move_library_cards (service role; destination-owner guard)

**Known gaps:**
- Star/unstar is not atomic across batches (partial progress is reported only on failure).

**Sources:** `nextjs/src/app/api/library/bulk/route.js:13`, `nextjs/src/app/api/library/bulk/route.js:21-42`, `nextjs/src/app/api/library/bulk/route.js:44-75`, `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:6-30`, `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:36-37`

#### `DELETE /api/library/bulk`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `ids`: non-empty array of UUID strings, de-duplicated, at most 10000 unique

**Response**
- `200`:
  - `success`: True

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | ids required | missing or empty. |
| 400 | ids must contain valid UUIDs | validation failed. |
| 500 | database message plus processed count | a batch failed (for example reserved stock) after earlier batches were deleted. |

**Effective permissions:** Session user; deletes run under RLS "own library" with an explicit user_id filter, in batches of 100.

**Depends on:** library_cards (delete in batches of 100); cascades: listings, card_photos, fb_export_snapshots; trigger phase45c_card_inventory_guard

**Known gaps:**
- Unlike single delete, bulk delete does not check active listings or remove stored condition photos (CONFIRMED difference; orphaned photo objects are INFERRED).

**Sources:** `nextjs/src/app/api/library/bulk/route.js:80`, `nextjs/src/app/api/library/bulk/route.js:88-108`

#### `GET /api/library/sets`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `sets`:
    - item:
      - `set_code`: string
      - `set_name`: string|null
- `headers`: Cache-Control: private, max-age=300

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 500 | Failed to load sets | query error. |

**Effective permissions:** Session user only; own library rows under RLS.

**Depends on:** library_cards (paged select, own rows); card_index (inner join)

**Sources:** `nextjs/src/app/api/library/sets/route.js:5`, `nextjs/src/lib/libraryQueries.js:198-224`

## Data, constraints and dependencies
- `binders` (6 columns): owner, name 1 to 60 characters, default flag; at most one default binder per owner.
- `library_cards` (12 columns): owner, binder, printing, quantity 1 to 9999, finish (normal, foil, etched), condition (M, NM, LP, MP, HP, DMG), language, starred, purchase price and currency, date added. Unique key: owner + binder + printing + finish + condition + language (`supabase/migrations/20260101000000_dbb_baseline.sql:92-106`).
- Row-level security "own binders" and "own library" give each owner full access to their own rows. Service-only functions: `import_library_cards`, `move_library_cards`, `update_library_card_and_invalidate_export` (final rights in [[Tech-Permissions-Matrix]]).
- `move_library_cards` now refuses a destination binder that does not belong to the user (error code 42501) and is executable by the service role only (`supabase/migrations/20261015000000_private_writer_rpc_execute.sql:6-30,36-37`). The bulk-move route verifies the binder with the user's session first and then calls the function with the service client.
- Inventory guard: a trigger blocks reducing a card below its reserved copies and blocks deleting a card that has reservations (`supabase/migrations/20260726000000_phase45c_cart_hardening.sql:890-908`).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| No session | 401 on every route | CONFIRMED each handler |
| Move to a binder the user does not own | 404 (route) and error 42501 (function) | CONFIRMED `nextjs/src/app/api/library/bulk/route.js:50-59` |
| Delete the default binder | 400 | CONFIRMED `nextjs/src/app/api/binders/[id]/route.js:46-48` |
| Reduce copies below an active listing | 409 with the listing id and listed copies; 503 if the guard cannot run | CONFIRMED `nextjs/src/app/api/library/[id]/route.js:35-98` |
| Delete one card with an active listing | 409 | CONFIRMED `nextjs/src/app/api/library/[id]/route.js:170-183` |
| Delete a binder or bulk-delete cards that hold reservations | The reserved-stock trigger rejects the delete (500 from the route) | CONFIRMED trigger; route status INFERRED |
| Bulk star or delete fails midway | 500 with a processed count; earlier batches stay applied | CONFIRMED `nextjs/src/lib/postgrestBatch.js:57-72` |
| Change condition or finish | Atomic update that also forgets any remembered sale-image snapshot | CONFIRMED `supabase/migrations/20260717010000_phase40_expand.sql:140-176` |
| Merge binders | All card ids of the source are moved, then the source binder is deleted | CONFIRMED `nextjs/src/app/api/binders/merge/route.js:49-85` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Library grid, filters, sorting, select all | `LibraryWithRail` → `LibraryView` → `LibraryCard`, `AdvancedSearchPanel`, `FilterSheet` | `GET /api/library` (rows and `ids_only`), `GET /api/library/sets` | `library_cards`, `card_index` | `nextjs/scripts/phase41-test-search-sort-filter.mjs`, `nextjs/scripts/phase42-test-library-price-detail.mjs`; `/api/library/sets` has no test mention |
| Card detail edit and delete | `LibraryView` → `CardDetailModal` | `PATCH/DELETE /api/library/[id]` | `library_cards`, `listings`, RPC `update_library_card_and_invalidate_export` | `nextjs/scripts/phase29-test-quantity-validation.mjs`, `nextjs/scripts/phase40-test-photo-promotion.mjs` |
| Bulk star, unstar, move, delete | `LibraryView` | `PATCH/DELETE /api/library/bulk` | `library_cards`, RPC `move_library_cards` | RPC covered by `nextjs/scripts/phase40-test-rpc-execute.mjs`; no test mentions the route |
| Binder rail: create, rename, delete | `BinderRail`, `BinderPicker` | `GET/POST /api/binders`, `PATCH/DELETE /api/binders/[id]` | `binders`, `library_cards` | `nextjs/scripts/regression-suite.mjs` |
| Merge binders | `BinderRail` | `POST /api/binders/merge` | `binders`, `library_cards`, RPC `move_library_cards` | none found |
| Binder pages | `app/binders/page.js` and `app/binders/[id]/page.js` only redirect to the library (the second keeps the binder id in the link) | none | none | none found |

## Test coverage
Presence only (CONFIRMED): `nextjs/scripts/phase29-test-quantity-validation.mjs`, `nextjs/scripts/phase41-test-search-sort-filter.mjs`, `nextjs/scripts/phase42-test-library-price-detail.mjs`, `nextjs/tests/library-bazaar-passe.spec.js`, `nextjs/tests/library-detail-passc.spec.js`, `supabase/tests/rpc_execute_privileges.sql`.

## Known gaps
- Binder merge reads up to 50000 ids but the local API configuration caps responses at 1000 rows (`supabase/config.toml:11`); the hosted value is UNKNOWN. If the cap applies, cards beyond it are not moved and are deleted with the source binder (INFERRED data-loss risk).
- Bulk delete skips the active-listing check and the stored-photo cleanup that single delete performs (CONFIRMED difference; orphaned photo files INFERRED).
- The profile statistics and the collection value read the whole library without paging, so they can under-count above the cap (INFERRED).
- Single-card edit with an invalid value returns the database message; the "Not found" branches of binder rename and the direct card update are unreachable because the single-row read errors first (CONFIRMED code order).

Related: [[Tech-API-Reference]], [[Tech-Data-Model]], [[Business-Requirements-Breakdown]].

## Sources
- `nextjs/src/app/api/binders/route.js:29`
- `nextjs/src/app/api/binders/route.js:37-66`
- `nextjs/src/app/api/binders/route.js:4`
- `nextjs/src/app/api/binders/route.js:9-26`
- `supabase/migrations/20260101000000_dbb_baseline.sql:159-160`
- `nextjs/src/app/api/binders/[id]/route.js:4`
- `nextjs/src/app/api/binders/[id]/route.js:9-29`
- `nextjs/src/app/api/binders/[id]/route.js:32`
- `nextjs/src/app/api/binders/[id]/route.js:37-61`
- `supabase/migrations/20260101000000_dbb_baseline.sql:92-94`
- `nextjs/src/app/api/binders/merge/route.js:12`
- `nextjs/src/app/api/binders/merge/route.js:28-72`
- `nextjs/src/app/api/binders/merge/route.js:75-85`
- `supabase/config.toml:11`
- `nextjs/src/app/api/library/route.js:5`
- `nextjs/src/app/api/library/route.js:30-56`
- `nextjs/src/lib/libraryQueries.js:105-169`
- `nextjs/src/lib/libraryQueries.js:176-196`
- `nextjs/src/app/api/library/[id]/route.js:100`
- `nextjs/src/app/api/library/[id]/route.js:105-134`
- `nextjs/src/app/api/library/[id]/route.js:136-153`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:42-43`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:890-908`
- `nextjs/src/app/api/library/[id]/route.js:156`
- `nextjs/src/app/api/library/[id]/route.js:161-200`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:896-898`
- `nextjs/src/app/api/library/add/route.js:15`
- `nextjs/src/app/api/library/add/route.js:37-50`
- `nextjs/src/app/api/library/add/route.js:54-102`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:34-35`
- `nextjs/src/app/api/library/bulk/route.js:13`
- `nextjs/src/app/api/library/bulk/route.js:21-42`
- `nextjs/src/app/api/library/bulk/route.js:44-75`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:6-30`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:36-37`
- `nextjs/src/app/api/library/bulk/route.js:80`
- `nextjs/src/app/api/library/bulk/route.js:88-108`
- `nextjs/src/app/api/library/sets/route.js:5`
- `nextjs/src/lib/libraryQueries.js:198-224`
- `nextjs/src/lib/libraryQueries.js:105-224`
- `nextjs/src/lib/postgrestBatch.js:1-86`
- `supabase/migrations/20260101000000_dbb_baseline.sql:49-109`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:6-30`
- `supabase/config.toml:11`
