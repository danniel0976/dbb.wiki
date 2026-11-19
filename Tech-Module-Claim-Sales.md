# Technical FSD — Claim Sales

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Claim-Sales]].

## Purpose and user-facing behaviour
A seller groups several of their photographed cards into one named, timed sale. Buyers browse and follow the sale, inspect each card and add any chosen cards to the cart; no all-or-nothing purchase is required. The seller can edit the description and featured card, or cancel.

## Components and libraries
- Screens: `nextjs/src/app/claim-sales/page.js` (list), `nextjs/src/app/claim-sales/[id]/page.js` (detail, rendered on the server with its own reads).
- Components: `ClaimSalesBrowse.js`, `ClaimSaleList.js`, `ClaimSaleView.js`, `ClaimSaleCard.js`, `ClaimSaleInspector.js`, `library-detail/ClaimSaleForm.js` (creation form, opened from the library).
- Libraries: `nextjs/src/lib/claimSaleAvailability.mjs`, `nextjs/src/lib/claimSaleThumbnails.mjs`.

## API contracts
#### `GET /api/claim-sales`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `page`: integer >= 1, page size 20
  - `sort`: "newest" (default), "most_followed", "ending_soon"
  - `set_code`: exact
  - `user_id`: seller id
  - `search`: title substring

**Response**
- `200`:
  - `claim_sales`:
    - item:
      - `id`: uuid
      - `title`: string
      - `description`: string|null
      - `set_code`: string|null
      - `user_id`: uuid
      - `expires_at`: ISO
      - `delivery_option`: string
      - `created_at`: ISO
      - `status`: "active"
      - `seller_name`: string|null
      - `card_count`: integer
      - `follower_count`: integer
      - `featured_image_uri`: string|null
  - `total`: integer
  - `hasMore`: boolean
  - `page`: integer
  - `note`: present only when the table is missing
- `failure`: 200 with claim_sales [], total 0, hasMore false, page 1

| Status | Code or message | When |
|---|---|---|
| 200 | no error status | every failure degrades to an empty successful result; this route never returns an error status. |

**Effective permissions:** Public; privileged read of active unexpired sales only.

**Depends on:** claim_sales (privileged select); profiles (display_name); listings, library_cards, card_index (thumbnails and counts); follows (counts)

**Known gaps:**
- most_followed loads every active sale and sorts in the application; errors are hidden behind an empty list.

**Sources:** `nextjs/src/app/api/claim-sales/route.js:25`, `nextjs/src/app/api/claim-sales/route.js:43-54`, `nextjs/src/app/api/claim-sales/route.js:58-152`, `nextjs/src/app/api/claim-sales/route.js:154-238`

#### `POST /api/claim-sales`
**Who can call:** session + complete seller payment profile. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `title`: string, required (only checked for non-empty after trim)
  - `description`: string|null
  - `set_code`: string|null
  - `duration_hours`: integer 1..24
  - `delivery_option`: "pickup" only
  - `card_ids`: non-empty array of library row ids (UUID strings, at most 10000 unique)
  - `quantities`: map {card id: copies} or an array aligned with card_ids; default 1 each

**Response**
- `201`:
  - `claim_sale`: the created claim_sales row
  - `listings`: array of created listing rows (multiplier 3.0, status "active", expires_at equal to the sale expiry)
- `partial_failure`:
  - `claim_sale`: row
  - `listings`: []
  - `warning`: code
  - `code`: code

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 422 | MERCHANT_PROFILE_REQUIRED | incomplete payment profile. |
| 400 | Invalid JSON | body not JSON. |
| 400 | Title is required | blank title. |
| 400 | duration_hours must be an integer between 1 and 24 | bad duration. |
| 400 | delivery_option must be pickup | other value. |
| 400 | card_ids must be a non-empty array | missing. |
| 400 | card_ids must contain valid UUIDs and at most 10,000 unique cards | dedupe failed. |
| 400 | quantities must be positive integers | bad quantity (body has library_card_id). |
| 500 | Failed to verify card ownership | owned read failed. |
| 403 | One or more cards not found in your library | unowned card. |
| 400 | Cannot list N copies; you only own M of this card | above owned copies. |
| 422 | All cards in a claim sale must have condition photos | missing photos (body lists missing_photos). |
| 409 | One or more cards are already actively listed | conflicting active listing (body lists conflicting_cards, in_claim_sales, as_singles). |
| 409 | One or more cards are already actively listed (race condition detected) | unique violation at insert; the new parent sale is removed. |
| 503 | Claim sales table not yet migrated. Please run migration-013. | missing table. |
| 500 | CLAIM_SALE_CREATE_FAILED | parent insert failed (this includes the database title-length check, see gaps). |
| 409/503/500 | warning + code | parent created but the linked listings failed (stockError code; a 500 becomes 503); body returns the parent with an empty listings array. |

**Effective permissions:** Session user. Card ownership is checked under RLS; the photo check, conflict check and both inserts use the privileged client because claim_sales mutations are service-only in the final chain.

**Depends on:** library_cards (select owned, batched); card_photos (privileged select); listings (privileged select of conflicts; insert); claim_sales (privileged insert); triggers on listings (merchant profile, reservations)

**Known gaps:**
- Title discrepancy: the route accepts any non-empty title, but the database check chk_claim_sale_title_length (3 to 60 trimmed characters, added NOT VALID) rejects new rows outside that range, so such a request fails with CLAIM_SALE_CREATE_FAILED (CONFIRMED sources; the exact failing status is INFERRED as 500).
- The parent sale and its listings are separate writes; a listings failure leaves the parent behind (apart from the unique-violation cleanup).

**Sources:** `nextjs/src/app/api/claim-sales/route.js:242`, `nextjs/src/app/api/claim-sales/route.js:249-300`, `nextjs/src/app/api/claim-sales/route.js:302-388`, `nextjs/src/app/api/claim-sales/route.js:390-421`, `nextjs/src/app/api/claim-sales/route.js:435-489`, `supabase/migrations/20260727000000_phase45c_claim_sale_lifecycle_contract.sql:6-14`

#### `GET /api/claim-sales/[id]`
**Who can call:** public; optional session. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: claim sale id

**Response**
- `200`:
  - `id`: uuid
  - `title`: string
  - `description`: string|null
  - `set_code`: string|null
  - `user_id`: uuid
  - `duration_hours`: integer
  - `expires_at`: ISO
  - `status`: string
  - `delivery_option`: string
  - `created_at`: ISO
  - `seller_name`: string|null
  - `is_owner`: boolean
  - `listings`: array (listing + library card + catalog fields)
  - `is_following`: boolean
  - `follower_count`: integer

| Status | Code or message | When |
|---|---|---|
| 503 | Claim sales not yet available | missing table. |
| 404 | Claim sale not found | unknown id (any status). |
| 500 | Failed to load claim sale | other failure. |

**Effective permissions:** Public: any caller can read any claim sale by id, including ended or cancelled ones; the session only personalises is_owner and is_following.

**Depends on:** claim_sales, profiles, listings, library_cards, card_index, follows (privileged reads)

**Known gaps:**
- No in-app screen calls this route: the sale page renders on the server with its own reads (CONFIRMED by search).

**Sources:** `nextjs/src/app/api/claim-sales/[id]/route.js:18`, `nextjs/src/app/api/claim-sales/[id]/route.js:26-45`, `nextjs/src/app/api/claim-sales/[id]/route.js:92-126`

#### `POST /api/claim-sales/[id]/cancel`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: claim sale id

**Response**
- `200`:
  - `success`: True
  - `claim_sale`: the cancelled claim_sales row
- `side_effect`: child listings become expired, their reservations are released, and all follows of the sale are deleted

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 404 | Claim sale not found | CLAIM_SALE_NOT_FOUND. |
| 403 | Only the owner can cancel this claim sale | CLAIM_SALE_NOT_OWNER. |
| 409 | CLAIM_SALE_NOT_ACTIVE | sale is not active. |
| 503 | Claim sales not yet available | missing table. |
| 409 | LISTING_OWNERSHIP_CONFLICT | a child listing owner differs from its card owner. |
| 500 | CLAIM_SALE_CANCEL_FAILED | other failure. |

**Effective permissions:** Session user; the service-only function phase45c_cancel_claim_sale re-checks that the actor owns the sale. No payment-profile gate.

**Depends on:** RPC phase45c_cancel_claim_sale (claim_sales, listings, marketplace_card_reservations); follows (privileged delete by claim_sale_id)

**Known gaps:**
- Cancelling does not look at open orders; stock already moved to an order stays reserved by the order.

**Sources:** `nextjs/src/app/api/claim-sales/[id]/cancel/route.js:11`, `nextjs/src/app/api/claim-sales/[id]/cancel/route.js:22-45`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:149-176`

#### `PATCH /api/claim-sales/[id]/edit`
**Who can call:** session + owner + complete seller payment profile. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: claim sale id
- `body`:
  - `description`: string|null, optional (trimmed, empty becomes null)
  - `featured_listing_id`: listing id of this sale, or null/empty to clear, optional
- `rule`: at least one of the two fields

**Response**
- `200`:
  - `success`: True

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 422 | MERCHANT_PROFILE_REQUIRED | incomplete payment profile. |
| 400 | Invalid JSON | body not JSON. |
| 503 | Claim sales not yet available | missing table. |
| 404 | Claim sale not found | unknown id. |
| 403 | Only the owner can edit this claim sale | not owner. |
| 400 | Cannot edit a <status> claim sale | sale not active. |
| 400 | Featured listing not found in this claim sale | listing not part of the sale. |
| 400 | No updatable fields provided | empty update. |
| 500 | CLAIM_SALE_EDIT_FAILED | other failure. |

**Effective permissions:** Session user; ownership is checked in the handler; the update uses the privileged client (claim_sales writes are service-only).

**Depends on:** claim_sales (privileged select, update); listings (privileged select); profiles (merchant profile read)

**Sources:** `nextjs/src/app/api/claim-sales/[id]/edit/route.js:19`, `nextjs/src/app/api/claim-sales/[id]/edit/route.js:27-30`, `nextjs/src/app/api/claim-sales/[id]/edit/route.js:43-100`

## Data, constraints and dependencies
- `claim_sales` (11 columns): owner, title, description, set code, duration 1 to 24 hours, expiry, status (active, expired, cancelled), delivery option (database allows pickup, shipping or both), featured listing, created time.
- Listings join a sale through `listings.claim_sale_id`; a sale's listings are created at multiplier 3.0 with the sale's expiry.
- Final permissions: sale rows are readable by signed-in users (policies "owner claim_sales select" and "authenticated claim_sales select"); insert, update and delete are revoked from clients and granted to the service role only (`supabase/migrations/20260727000000_phase45c_claim_sale_lifecycle_contract.sql:6-14`). Every write in the routes therefore uses the privileged client.
- Lifecycle functions (service only): `phase45c_cancel_claim_sale`, `phase45c_expire_claim_sale`, `phase45c_end_claim_sale`, `phase45c_reconcile_expired_listings`, lock helpers. Cancelling or expiring a sale expires its child listings and releases their reservations; cards are never unlinked into Singles (`supabase/migrations/20260726000000_phase45c_cart_hardening.sql:120-147`).
- A check constraint `chk_claim_sale_title_length` (3 to 60 trimmed characters) was added `NOT VALID`, so it applies to new and changed rows only (`supabase/migrations/20260724000000_phase45_auctions_expand.sql:305-306`).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Any card without a condition photo | 422 with the missing cards | CONFIRMED `nextjs/src/app/api/claim-sales/route.js:331-346` |
| Card not owned | 403 | CONFIRMED `nextjs/src/app/api/claim-sales/route.js:314-318` |
| Card already in an active sale or an active Single | 409 listing the conflicts; nothing is taken over | CONFIRMED `nextjs/src/app/api/claim-sales/route.js:348-381` |
| Race: another listing wins the unique key | 409; the new parent sale is removed | CONFIRMED `nextjs/src/app/api/claim-sales/route.js:463-471` |
| Parent saved but listings fail | Response returns the parent with an empty listings array and a warning code | CONFIRMED `nextjs/src/app/api/claim-sales/route.js:479-489` |
| Title shorter than 3 or longer than 60 characters | The route accepts it, the database check rejects the insert, the caller sees CLAIM_SALE_CREATE_FAILED | CONFIRMED sources; failing status INFERRED as 500 |
| Delivery option other than pickup | 400 (route); the database would allow shipping or both | CONFIRMED `nextjs/src/app/api/claim-sales/route.js:11,269-271` |
| Owner edits an ended sale | 400 | CONFIRMED `nextjs/src/app/api/claim-sales/[id]/edit/route.js:64-66` |
| Cancel | Sale cancelled, child listings expired, follows of the sale deleted | CONFIRMED `nextjs/src/app/api/claim-sales/[id]/cancel/route.js:22-43` |
| Sale list sorted by popularity | All active sales are loaded and sorted in the application | CONFIRMED `nextjs/src/app/api/claim-sales/route.js:58-152` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Browse sales | `app/claim-sales/page.js` → `ClaimSaleList`, `ClaimSalesBrowse` (also embedded in `BazaarView`) | `GET /api/claim-sales` (browse component), plus server reads in the page | `claim_sales`, `listings`, `follows` | `nextjs/scripts/phase45c-test-claim-sale-ui.mjs`, `nextjs/tests/phase45c-claim-sale-uat.spec.js` |
| Sale detail | `app/claim-sales/[id]/page.js` → `ClaimSaleView` → `ClaimSaleCard`, `ClaimSaleInspector` | `GET /api/claim-sales/[id]` has no in-app caller (the page reads directly); inspector uses `POST /api/cart` and `GET /api/listings/[id]/condition-proof` | `claim_sales`, `listings`, `card_photos` | same as above |
| Create a sale | `LibraryView` → `CardDetailModal` / bulk bar → `library-detail/ClaimSaleForm` | `POST /api/claim-sales` | `claim_sales`, `listings`, `card_photos` | `nextjs/scripts/phase29-test-quantity-validation.mjs`, `nextjs/scripts/phase45c-runtime-cart-uat.mjs` |
| Edit or cancel (owner) | `ClaimSaleView` | `PATCH /api/claim-sales/[id]/edit`, `POST /api/claim-sales/[id]/cancel` | RPC `phase45c_cancel_claim_sale`, `follows` | `nextjs/scripts/phase45c-test-cart-hardening-repair.mjs`, `supabase/tests/phase45c_cart_hardening.sql` |
| Follow a sale | `ClaimSalesBrowse`, `ClaimSaleView` | `GET/POST/DELETE /api/follows` (see [[Tech-Module-Follows]]) | `follows` | `nextjs/scripts/phase45c-test-follows-safe-errors.mjs` |

## Test coverage
Presence only (CONFIRMED): the scripts and specs above and `supabase/tests/phase45c_cart_hardening.sql`.

## Known gaps
- Title discrepancy (route vs database rule) as in the matrix; Auctions apply a stricter title filter than Claim Sales and Singles (see [[Tech-Module-Auctions]]); there is no unified title rule.
- Creation is several separate writes (parent, then listings) with compensation only for the unique-key race.
- The detail route is public for any sale id including cancelled ones; no screen uses it.
- `delivery_option` allows shipping in the database but the application is pickup-only.

Related: [[Tech-Module-Listings]], [[Tech-Module-Cart-Checkout]], [[Business-Requirements-Selling]].

## Sources
- `nextjs/src/app/api/claim-sales/route.js:25`
- `nextjs/src/app/api/claim-sales/route.js:43-54`
- `nextjs/src/app/api/claim-sales/route.js:58-152`
- `nextjs/src/app/api/claim-sales/route.js:154-238`
- `nextjs/src/app/api/claim-sales/route.js:242`
- `nextjs/src/app/api/claim-sales/route.js:249-300`
- `nextjs/src/app/api/claim-sales/route.js:302-388`
- `nextjs/src/app/api/claim-sales/route.js:390-421`
- `nextjs/src/app/api/claim-sales/route.js:435-489`
- `supabase/migrations/20260727000000_phase45c_claim_sale_lifecycle_contract.sql:6-14`
- `nextjs/src/app/api/claim-sales/[id]/route.js:18`
- `nextjs/src/app/api/claim-sales/[id]/route.js:26-45`
- `nextjs/src/app/api/claim-sales/[id]/route.js:92-126`
- `nextjs/src/app/api/claim-sales/[id]/cancel/route.js:11`
- `nextjs/src/app/api/claim-sales/[id]/cancel/route.js:22-45`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:149-176`
- `nextjs/src/app/api/claim-sales/[id]/edit/route.js:19`
- `nextjs/src/app/api/claim-sales/[id]/edit/route.js:27-30`
- `nextjs/src/app/api/claim-sales/[id]/edit/route.js:43-100`
- `supabase/migrations/20260101000000_dbb_baseline.sql:618-653`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:99-214`
- `supabase/migrations/20260727000000_phase45c_claim_sale_lifecycle_contract.sql:6-17`
- `nextjs/src/app/claim-sales/[id]/page.js:25-40`
- `nextjs/src/components/ClaimSaleView.js:147-188`
