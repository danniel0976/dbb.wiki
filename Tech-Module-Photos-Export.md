# Technical FSD — Condition photos and sale-image export

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Photos-Export]].

## Purpose and user-facing behaviour
A seller photographs the actual card (condition proof) from the card detail screen. A photo is required before the card can be offered. The seller can also generate a promotional sale image in the browser; the server remembers only the price and photo version used, not the image pixels.

## Components and libraries
- `nextjs/src/components/CameraCapture.js` (camera and upload), `nextjs/src/components/library-detail/PhotoSection.js` (shows the photo), `nextjs/src/components/FacebookSaleImage.js` (image generator, uses `/api/pricing/batch` and the export route), `nextjs/src/components/ClaimSaleCard.js` (reads the owner photo).
- Unreferenced prototype: `nextjs/src/components/ClaimSaleImageGenerator.js` has no importer.

## API contracts
#### `GET /api/facebook-export/[libraryCardId]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `libraryCardId`: UUID of an owned library row

**Response**
- `200`:
  - `snapshot`:
    - `multiplier`: number
    - `ckd_usd_snapshot`: number
    - `myr_price_snapshot`: number
    - `generation_id`: uuid
    - `photo_storage_path`: string
    - `generated_at`: ISO string
  - `none`: snapshot is null when nothing remembered

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid library card ID | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 404 | Library card not found | no such row. |
| 403 | Forbidden | not owner. |
| 500 | Could not load card | card read failed. |
| 500 | Could not load export snapshot | snapshot read failed. |

**Effective permissions:** Session user must own the card (checked in the handler; reads use the privileged client).

**Depends on:** library_cards (privileged select with card_index and card_photos); fb_export_snapshots (privileged select)

**Sources:** `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:228`, `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:106-122`, `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:236-244`

#### `POST /api/facebook-export/[libraryCardId]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `libraryCardId`: UUID of an owned library row
- `body_prepare`:
  - `action`: "prepare"
  - `multiplier`: number 2.5, 2.8 or 3 (no other keys allowed)
- `body_commit`:
  - `action`: "commit"
  - `preparation_token`: string, 80..12000 characters, signed value returned by prepare (no other keys allowed)

**Response**
- `200_prepare`:
  - `version`: 1
  - `user_id`: uuid
  - `library_card_id`: uuid
  - `generation_id`: v4 uuid
  - `scryfall_id`: string
  - `photo_storage_path`: string
  - `card_name`: string
  - `set_code`: string (upper case)
  - `collector_number`: string
  - `condition`: string
  - `finish`: string
  - `photo_url`: signed access, 300 seconds
  - `ckd_usd`: number
  - `myr_price`: number
  - `multiplier`: number
  - `prepared_at`: epoch seconds
  - `expires_at`: epoch seconds (+300)
  - `preparation_token`: string
- `200_commit`:
  - `snapshot`: saved fb_export_snapshots row
  - `preparation`: the verified preparation

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid library card ID | not a UUID. |
| 400 | Invalid JSON | body not JSON. |
| 400 | action must be prepare or commit | bad action or body shape. |
| 400 | multiplier must be 2.5, 2.8 or 3.0 | bad multiplier or extra keys. |
| 400 | Invalid snapshot commit fields | extra keys on commit. |
| 400 | Invalid or tampered generation preparation | signature or schema check failed. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 403 | Forbidden | not owner. |
| 404 | Library card not found | no such row. |
| 409 | EXPORT_PREPARATION_STALE | card, photo, condition, finish, expiry or price changed (body lists reasons and a refreshed current preparation). |
| 422 | A condition photo is required | no stored photo. |
| 422 | CardKingdom price unavailable for this finish | price missing or not finite. |
| 503 | Price data unavailable | price cache unavailable. |
| 500 | Could not prepare condition photo | signing failed. |
| 500 | Could not remember generated image | save_fb_export_snapshot failed. |

**Effective permissions:** Session user must own the card. The commit is bound to the caller by an integrity-protected token and written by the service-only save_fb_export_snapshot, which re-checks condition, finish and photo path under row locks.

**Depends on:** library_cards, card_index, card_photos (privileged select); storage bucket card-photos (signed read); RPC save_fb_export_snapshot (fb_export_snapshots upsert)

**Known gaps:**
- The token signing secret is the privileged database key (a coupling noted as a design gap).

**Sources:** `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:247`, `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:259-285`, `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:287-309`, `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:198-226`, `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:40-41`

#### `POST /api/photos`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `library_card_id`: string, required; must be a card owned by the caller

**Response**
- `200`:
  - `upload_url`: string, signed direct-upload address
  - `storage_path`: "<caller id>/<card id>/<random v4 id>.jpg"
  - `library_card_id`: echo

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | library_card_id is required | missing. |
| 403 | Card not found in your library | not owned (also returned for a malformed id). |
| 503 | Photo storage not configured yet. Ask support to apply migration-010. | bucket missing. |
| 500 | Could not create upload URL | other storage error. |

**Effective permissions:** Session user; ownership is verified with the privileged client; the file never passes through the application server.

**Depends on:** library_cards (privileged select by id and owner); storage bucket card-photos (create signed upload address)

**Known gaps:**
- The declared 120-second upload lifetime constant is not passed to the storage call (CONFIRMED unused).

**Sources:** `nextjs/src/app/api/photos/route.js:22`, `nextjs/src/app/api/photos/route.js:34-77`

#### `GET /api/photos/[libraryCardId]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `libraryCardId`: library row id
- `query`:
  - `size`: "small" returns a 640 px wide variant

**Response**
- `200`:
  - `url`: string, signed access valid 300 seconds

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 404 | No photo found | no card_photos row. |
| 403 | Forbidden | photo belongs to another user. |
| 500 | Could not generate photo URL | signing failed. |

**Effective permissions:** Session user must own the photo row (checked in the handler; the lookup uses the privileged client).

**Depends on:** card_photos (privileged select); storage bucket card-photos (signed read)

**Sources:** `nextjs/src/app/api/photos/[libraryCardId]/route.js:21`, `nextjs/src/app/api/photos/[libraryCardId]/route.js:35-58`

#### `DELETE /api/photos/[libraryCardId]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `libraryCardId`: library row id

**Response**
- `200`:
  - `success`: True
  - `deleted_storage_path`: string|null
  - `photo_cleanup_pending`: boolean
- `missing_card`:
  - `success`: True

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 403 | Forbidden | card belongs to another user. |
| 500 | Could not delete card photo | delete_card_photo_and_invalidate_export failed. |

**Effective permissions:** Session user must own the card; the delete is performed by the service-only delete_card_photo_and_invalidate_export.

**Depends on:** library_cards (privileged select); RPC delete_card_photo_and_invalidate_export; storage bucket card-photos (remove)

**Known gaps:**
- Removing the photo does not withdraw an existing offer: the photo requirement is checked only when an offer or sale is created (CONFIRMED by absence).

**Sources:** `nextjs/src/app/api/photos/[libraryCardId]/route.js:64`, `nextjs/src/app/api/photos/[libraryCardId]/route.js:75-107`, `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:32-33`

#### `POST /api/photos/confirm`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `library_card_id`: string, required
  - `storage_path`: must equal "<caller id>/<card id>/<v4 id>.jpg"

**Response**
- `200`:
  - `success`: True
  - `url`: string|null signed preview 640 px wide, 300 seconds

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | library_card_id and storage_path are required | missing or not strings. |
| 403 | Storage path mismatch | prefix or v4 name pattern wrong. |
| 403 | Card not found in your library | not owned. |
| 404 | Upload not found - please try again | object missing in storage. |
| 413 | Photo too large (<n>KB). Maximum 500KB. | stored object larger than 512000 bytes; object removed. |
| 500 | Could not verify upload | storage list failed. |
| 500 | Could not confirm photo upload | promote_card_photo failed; candidate removed. |

**Effective permissions:** Session user; ownership via privileged client; promotion through promote_card_photo (service role only in the final chain), which also deletes the stored export snapshot.

**Depends on:** library_cards (select); storage bucket card-photos (list, remove, signed read); RPC promote_card_photo (card_photos upsert, fb_export_snapshots delete)

**Known gaps:**
- The size limit is enforced only when the storage metadata carries a size.

**Sources:** `nextjs/src/app/api/photos/confirm/route.js:23`, `nextjs/src/app/api/photos/confirm/route.js:40-60`, `nextjs/src/app/api/photos/confirm/route.js:77-115`, `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:38-39`

## Data, constraints and dependencies
- `card_photos` (5 columns): owner, library card (unique: one canonical photo per card), storage path, created time. A CHECK (added `NOT VALID`, so existing rows are exempt) requires new paths to look like `<owner>/<card>/<version 4 id>.jpg` (`supabase/migrations/20260717011500_phase40_contract.sql:9-16`).
- After the Phase 40 contract migration clients can only read their own photo rows; inserts, updates and deletes are revoked and happen through service-only functions. The storage policies for update and delete were dropped; the insert-into-own-folder policy "owner upload card photos" remains (`supabase/migrations/20260717011500_phase40_contract.sql:18-31`, `supabase/migrations/20260101000000_dbb_baseline.sql:481-488`).
- `fb_export_snapshots` (9 columns): unique per library card; foreign keys tie the snapshot to the card owner and to the exact current photo path, so replacing the photo removes the snapshot. Clients can read their own rows only (`supabase/migrations/20260717010000_phase40_expand.sql:17-51`).
- Functions (service only): `promote_card_photo`, `delete_card_photo_and_invalidate_export`, `save_fb_export_snapshot`, `update_library_card_and_invalidate_export`. A trigger also deletes the snapshot when condition or finish changes.
- Buckets: `card-photos` is private (5 MiB limit; JPEG, PNG, WebP); the route enforces 500 KiB at confirmation.

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Upload request for a card not owned | 403 | CONFIRMED `nextjs/src/app/api/photos/route.js:49-51` |
| Confirm with a path that is not the caller's versioned path | 403 Storage path mismatch | CONFIRMED `nextjs/src/app/api/photos/confirm/route.js:40-46` |
| Confirm with no stored object | 404 | CONFIRMED `nextjs/src/app/api/photos/confirm/route.js:72-75` |
| Object over 500 KiB | Object deleted, 413 | CONFIRMED `nextjs/src/app/api/photos/confirm/route.js:77-85` |
| Promotion fails | Candidate removed, previous photo untouched | CONFIRMED `nextjs/src/app/api/photos/confirm/route.js:95-100` |
| Promotion succeeds | Database reference swapped first, old bytes removed afterwards | CONFIRMED `nextjs/src/app/api/photos/confirm/route.js:102-106` |
| Listing expires or is removed | The photo stays | CONFIRMED (photos belong to the card) |
| Photo deleted while an offer exists | Offer stays; nothing re-checks the photo after creation | CONFIRMED by absence |
| Export prepare with no photo or no price | 422 | CONFIRMED `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:158-165` |
| Commit after photo, condition, finish, price or expiry changed | 409 EXPORT_PREPARATION_STALE with a fresh preparation | CONFIRMED `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:198-226` |
| Commit with a changed or forged token | 400 | CONFIRMED `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:81-104,277-280` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Take or retake the condition photo | `CardDetailModal` → `library-detail/PhotoSection` → `CameraCapture` | `POST /api/photos`, then `POST /api/photos/confirm`, `GET/DELETE /api/photos/[libraryCardId]` | `card_photos`, storage `card-photos`, RPCs `promote_card_photo`, `delete_card_photo_and_invalidate_export` | `nextjs/scripts/phase40-test-photo-promotion.mjs`, `nextjs/scripts/phase40-test-rpc-caller.mjs`, `supabase/phase40-integration-test.sql` |
| Show a seller photo in a sale | `ClaimSaleCard` | `GET /api/photos/[libraryCardId]` (owner view) and `GET /api/listings/[id]/condition-proof` (buyer view) | `card_photos` | `nextjs/tests/phase45c-claim-sale-uat.spec.js` |
| Sale-image export | `CardDetailModal` → `FacebookSaleImage` | `POST /api/pricing/batch`, `GET/POST /api/facebook-export/[libraryCardId]` | RPC `save_fb_export_snapshot`, `fb_export_snapshots` | `nextjs/scripts/phase40-runtime-api-test.mjs` |
| Camera geometry | `CameraCapture` | none | none | `nextjs/scripts/phase26-test-camera-geometry.mjs` |

## Test coverage
Presence only (CONFIRMED): the scripts above and `supabase/tests/rpc_execute_privileges.sql`.

## Known gaps
- The declared upload lifetime (120 seconds) is not passed to the storage call, so the real lifetime is the provider default (UNKNOWN).
- The size limit depends on the storage metadata carrying a size.
- The export commit token is signed with the privileged database key, coupling two unrelated secrets (design gap).
- Orphaned photo objects can remain after a bulk card delete (INFERRED, see [[Tech-Module-Library]]).
- Real storage retention and cleanup behaviour is UNKNOWN.

Related: [[Tech-Module-Listings]], [[Tech-Module-Pricing]], [[Business-Requirements-Selling]].

## Sources
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:228`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:106-122`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:236-244`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:247`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:259-285`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:287-309`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:198-226`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:40-41`
- `nextjs/src/app/api/photos/route.js:22`
- `nextjs/src/app/api/photos/route.js:34-77`
- `nextjs/src/app/api/photos/[libraryCardId]/route.js:21`
- `nextjs/src/app/api/photos/[libraryCardId]/route.js:35-58`
- `nextjs/src/app/api/photos/[libraryCardId]/route.js:64`
- `nextjs/src/app/api/photos/[libraryCardId]/route.js:75-107`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:32-33`
- `nextjs/src/app/api/photos/confirm/route.js:23`
- `nextjs/src/app/api/photos/confirm/route.js:40-60`
- `nextjs/src/app/api/photos/confirm/route.js:77-115`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:38-39`
- `supabase/migrations/20260717010000_phase40_expand.sql:17-258`
- `supabase/migrations/20260717011500_phase40_contract.sql:9-31`
- `nextjs/src/components/CameraCapture.js:182-201`
