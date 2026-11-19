# Technical FSD — Singles marketplace and discovery

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Listings]].

## Purpose and user-facing behaviour
Browse timed individual offers (Singles) in the Bazaar and on the home page, inspect the seller and a real condition photo, and offer owned copies at one of three price factors. Home showcases and the Bazaar read the same listings and the same stock.

## Components and libraries
- Screens: `nextjs/src/app/bazaar/page.js`, `nextjs/src/app/page.js`.
- Components: `nextjs/src/components/BazaarView.js`, `BazaarCard.js`, `BazaarDetailModal.js`, `HomeView.js`, `ShowcaseRow.js`, `FilterSheet.js`, `Sidebar.js`; seller side `nextjs/src/components/library-detail/ListingSection.js` (opened from `CardDetailModal`) and the bulk-list flow in `LibraryView`.
- Libraries: `nextjs/src/lib/listingsQueries.js`, `bazaarSearchState.js`, `bazaarShowcase.js`, `heroListings.js`, `stockErrors.js`, `merchantProfile.js`, `pricingCache.js`.

## API contracts
#### `GET /api/listings`
**Who can call:** public browse; session for owner lookup. **Evidence:** CONFIRMED.

**Request**
- `query_browse`:
  - `page`: integer >= 1, page size 24
  - `sort`: newest|price_high|price_low|name_az|cmc_low|cmc_high|rarity_low|rarity_high (aliases accepted, unknown becomes newest)
  - `search`: word-prefix match on card name (regex-escaped)
  - `setCode`: exact set code
  - `isFoil`: "true" (any non-normal finish) or "false" (normal)
  - `rarities`: comma list
  - `colors`: comma list, overlap match
  - `cardType`: substring of type line
  - `minPrice`: number, ignored if blank or not numeric
  - `maxPrice`: number, same
- `query_owner_lookup`:
  - `library_card_id`: when present the request is an owner lookup and every other parameter is ignored

**Response**
- `200_browse`:
  - `listings`:
    - item:
      - `id`: uuid
      - `user_id`: uuid
      - `multiplier`: number
      - `status`: string
      - `created_at`: ISO
      - `expires_at`: ISO
      - `quantity`: integer
      - `library_cards`:
        - `id`: uuid
        - `scryfall_id`: string
        - `foil`: string
        - `condition`: string
        - `quantity`: integer
        - `card_index`: object
      - `seller_count`: integer >= 1
      - `_myr_price`: number|null (only for price filter/sort requests)
  - `total`: integer (0 for price requests until filtered)
  - `hasMore`: boolean
  - `page`: integer
- `200_owner_lookup`:
  - `listing`:
    - `id`: uuid
    - `multiplier`: number
    - `status`: string
    - `created_at`: ISO
    - `expires_at`: ISO
    - `quantity`: integer
  - `absent`: listing is null (the only confirmed-absence signal)
- `failure_browse`: HTTP 200 with listings [], total 0, hasMore false, page 1 (errors are swallowed)

| Status | Code or message | When |
|---|---|---|
| 401 | UNAUTHORIZED | owner lookup without a session. |
| 503 | LISTING_LOOKUP_UNAVAILABLE | owner lookup failed for any reason other than a missing column. |

**Effective permissions:** Browse is public (privileged read, only status active and unexpired rows). Owner lookup requires a session and reads only the caller own listing under RLS.

**Depends on:** listings (browse via privileged client; owner lookup via session client); library_cards, card_index (inner joins); storage price cache (price filter and sort)

**Known gaps:**
- Price filtering and sorting loads every matching row (1000 per page) and sorts in the application.
- Browse hides all failures behind an empty 200, so an outage looks like an empty marketplace.

**Sources:** `nextjs/src/app/api/listings/route.js:51`, `nextjs/src/app/api/listings/route.js:64-108`, `nextjs/src/app/api/listings/route.js:111-132`, `nextjs/src/app/api/listings/route.js:225-305`

#### `POST /api/listings`
**Who can call:** session + complete seller payment profile. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `library_card_id`: string (single form)
  - `multiplier`: number: 2.5, 2.8 or 3.0
  - `duration_hours`: integer: 1, 3, 6, 12 or 24 (required)
  - `quantity`: integer >= 1, default 1 (single form)
  - `items`: array of the same fields (batch form); top-level duration_hours is the default for items
- `limits`: quantity must not exceed owned copies; library_card_id values must be UUID strings, at most 10000 unique

**Response**
- `201`:
  - `listings`: array of listing rows as stored (id, user_id, library_card_id, multiplier, quantity, status "active", expires_at, claim_sale_id null, created_at)

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 422 | MERCHANT_PROFILE_REQUIRED | seller payment profile incomplete (message from the gate). |
| 503 | MERCHANT_PROFILE_UNAVAILABLE | merchant columns missing. |
| 400 | Invalid JSON | body not JSON. |
| 400 | library_card_id required | item without a card. |
| 400 | multiplier must be 2.5, 2.8 or 3.0 | bad factor. |
| 400 | duration_hours required and must be 1, 3, 6, 12, or 24 | bad duration. |
| 400 | quantity must be a positive integer | bad quantity. |
| 400 | library_card_id values must be valid UUIDs and contain at most 10,000 unique cards | dedupe validation failed. |
| 500 | Failed to verify ownership | owned-card read failed. |
| 403 | One or more cards not found in your library | a card is not owned. |
| 400 | Cannot list N copies; you only own M of this card | quantity above owned copies (body has library_card_id). |
| 422 | A real-life card photo is required before listing. Please photograph your card first. | a card has no photo (body lists missing_photos). |
| 409 | LISTING_CONFLICT / LISTING_OWNERSHIP_CONFLICT / STOCK_STATE_CONFLICT / LISTING_UNAVAILABLE / LISTING_RESERVED_BY_ORDER | mapped by stockError from database messages and code 23505. |
| 500 | LISTING_CREATE_FAILED | any other write failure. |

**Effective permissions:** Session user. The merchant profile gate runs in the handler and again in the database trigger enforce_listing_merchant_profile. The upsert runs under RLS "owners manage own listings". Reservation triggers keep the shared stock ledger consistent.

**Depends on:** profiles (merchant profile read); library_cards (select owned, batched); card_photos (privileged select, batched); listings (upsert on library_card_id); triggers: listings_require_merchant_profile, listings_protect_active_orders, phase45c_listing_reservation_sync; marketplace_card_reservations (maintained by trigger)

**Known gaps:**
- An upsert on library_card_id silently replaces an existing listing of the same card (new factor, quantity and expiry).
- Items are validated one at a time and written in one upsert, but earlier validation does not make the batch all-or-nothing against concurrent changes beyond the database triggers.

**Sources:** `nextjs/src/app/api/listings/route.js:311`, `nextjs/src/app/api/listings/route.js:318-362`, `nextjs/src/app/api/listings/route.js:364-413`, `nextjs/src/app/api/listings/route.js:415-456`, `nextjs/src/lib/stockErrors.js:3-19`, `supabase/migrations/20260716000000_phase39_orders.sql:218-240`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:761-811`

#### `PATCH /api/listings/[id]`
**Who can call:** session + owner + complete seller payment profile. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: listing id
- `body`:
  - `multiplier`: number 2.5, 2.8 or 3.0
  - `quantity`: integer >= 1 and not above owned copies
  - `duration_hours`: integer 1, 3, 6, 12 or 24: sets expires_at to now + duration and status "active" (relist)
- `rule`: at least one field is required

**Response**
- `200`:
  - `listing`: updated row, or null if nothing matched

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 422 | MERCHANT_PROFILE_REQUIRED | incomplete seller payment profile. |
| 503 | MERCHANT_PROFILE_UNAVAILABLE | merchant columns missing. |
| 400 | Invalid JSON | body not JSON. |
| 400 | multiplier must be 2.5, 2.8 or 3.0 | bad factor. |
| 400 | quantity must be a positive integer | bad quantity. |
| 404 | Listing not found | quantity change on a listing the caller does not own. |
| 400 | Cannot list N copies; you only own M of this card | quantity above owned copies. |
| 400 | duration_hours must be 1, 3, 6, 12, or 24 | bad duration. |
| 400 | No fields to update | empty update. |
| 409 | LISTING_RESERVED_BY_ORDER / STOCK_STATE_CONFLICT / LISTING_CONFLICT | mapped from database messages. |
| 500 | LISTING_UPDATE_FAILED | other update failure. |

**Effective permissions:** Session user; RLS "owners manage own listings"; the reserved-listing trigger refuses changes while a non-final order holds the listing.

**Depends on:** listings (select, update); library_cards (privileged select quantity); profiles (merchant profile read); triggers: listings_protect_active_orders, phase45c_listing_reservation_sync, listings_require_merchant_profile

**Known gaps:**
- A relist (duration_hours) on a Claim Sale listing changes only that listing expiry and can desynchronise it from the sale (INFERRED).

**Sources:** `nextjs/src/app/api/listings/[id]/route.js:54`, `nextjs/src/app/api/listings/[id]/route.js:62-64`, `nextjs/src/app/api/listings/[id]/route.js:72-135`, `nextjs/src/app/api/listings/[id]/route.js:137-173`

#### `DELETE /api/listings/[id]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: listing id

**Response**
- `200`:
  - `success`: True

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 409 | LISTING_RESERVED_BY_ORDER / STOCK_STATE_CONFLICT / LISTING_CONFLICT | mapped from database messages (for example an active order reserves the listing). |
| 500 | LISTING_DELETE_FAILED | any other delete failure. |

**Effective permissions:** Session user; RLS "owners manage own listings" limits the delete to own rows; the trigger listings_protect_active_orders blocks deletion while a non-final order references the listing.

**Depends on:** listings (delete); triggers: listings_protect_active_orders, phase45c_listing_reservation_sync

**Known gaps:**
- Deleting a non-existent or foreign id still returns success (the delete matches zero rows).

**Sources:** `nextjs/src/app/api/listings/[id]/route.js:15`, `nextjs/src/app/api/listings/[id]/route.js:31-41`, `nextjs/src/lib/stockErrors.js:3-19`, `supabase/migrations/20260727000001_phase45c_protect_reserved_listing_identity.sql:36-65`

#### `GET /api/listings/[id]/condition-proof`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: listing id

**Response**
- `200`:
  - `photo_url`: string|null signed access, 640 px wide, 300 seconds; null when there is no photo or signing fails

| Status | Code or message | When |
|---|---|---|
| 400 | Listing ID required | empty id. |
| 404 | Listing not found or no longer active | not active, expired, or not found. |

**Effective permissions:** Public and unauthenticated, but only for an active unexpired offer; the photo is served as short-lived signed access.

**Depends on:** listings (privileged select); card_photos (privileged select); storage bucket card-photos (signed read)

**Sources:** `nextjs/src/app/api/listings/[id]/condition-proof/route.js:20`, `nextjs/src/app/api/listings/[id]/condition-proof/route.js:31-58`, `nextjs/src/app/api/listings/[id]/condition-proof/route.js:61-88`

#### `GET /api/listings/[id]/seller`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: listing id

**Response**
- `200`:
  - `seller`:
    - `id`: uuid of the seller
    - `display_name`: string ("Seller" when unset)
    - `member_since`: ISO string|null

| Status | Code or message | When |
|---|---|---|
| 400 | Listing ID required | empty id. |
| 404 | Listing not found or no longer active | not active, expired, or not found. |

**Effective permissions:** Public and unauthenticated for active unexpired offers; returns name and member-since only (no payment details).

**Depends on:** listings (privileged select with library_cards); profiles (privileged select of display_name, created_at)

**Sources:** `nextjs/src/app/api/listings/[id]/seller/route.js:20`, `nextjs/src/app/api/listings/[id]/seller/route.js:31-54`, `nextjs/src/app/api/listings/[id]/seller/route.js:59-76`

#### `GET /api/listings/card/[scryfallId]`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `scryfallId`: printing id; an empty value returns {"listings": []}

**Response**
- `200`:
  - `listings`:
    - item:
      - `id`: uuid
      - `user_id`: uuid
      - `multiplier`: number
      - `status`: string
      - `created_at`: ISO
      - `expires_at`: ISO
      - `quantity`: integer
      - `library_cards`:
        - `id`: uuid
        - `scryfall_id`: string
        - `foil`: string
        - `condition`: string
        - `quantity`: integer
        - `card_index`:
          - `name`: string
          - `set_code`: string
          - `set_name`: string|null
          - `collector_number`: string
          - `rarity`: string|null
          - `type_line`: string|null
          - `colors`: array
          - `cmc`: number|null
          - `mana_cost`: string|null
      - `seller_name`: string|null
- `failure`: 200 with listings []

| Status | Code or message | When |
|---|---|---|
| 200 | no error status | every failure degrades to an empty successful result; this route never returns an error status. |

**Effective permissions:** Public, unauthenticated. Public browse: the handler reads with the privileged client, which is why anonymous callers can see active unexpired offers; direct table reads by signed-in users are limited by the policy "authenticated can view active listings". The response exposes the seller user id and display name.

**Depends on:** listings (privileged select); library_cards, card_index (inner joins); profiles (privileged select of display_name)

**Known gaps:**
- Errors are hidden behind an empty list.

**Sources:** `nextjs/src/app/api/listings/card/[scryfallId]/route.js:17`, `nextjs/src/app/api/listings/card/[scryfallId]/route.js:26-52`, `nextjs/src/app/api/listings/card/[scryfallId]/route.js:61-80`

#### `GET /api/listings/facets`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `sets`:
    - item:
      - `code`: string
      - `name`: string
  - `rarities`:
    - string
  - `cardTypes`:
    - one of the sixteen known top-level types, in fixed order
- `failure`: 200 with all three arrays empty

| Status | Code or message | When |
|---|---|---|
| 200 | no error status | every failure degrades to an empty successful result; this route never returns an error status. |

**Effective permissions:** Public, unauthenticated; privileged read of active unexpired offers only.

**Depends on:** listings (privileged paged select); library_cards, card_index (inner joins)

**Sources:** `nextjs/src/app/api/listings/facets/route.js:18`, `nextjs/src/lib/listingsQueries.js:29-74`

## Data, constraints and dependencies
- `listings` (9 columns): owner, library card (unique: one listing per library row), multiplier (2.5, 2.8 or 3.0), status, created and expiry time, quantity (offered copies, 0 or more), optional Claim Sale link (`supabase/migrations/20260101000000_dbb_baseline.sql:198-206,408-418,637,663-671`; quantity floor relaxed at `supabase/migrations/20260716000000_phase39_orders.sql:79-81`).
- Triggers: seller payment check on insert or status change (`listings_require_merchant_profile`); reserved-listing protection on update and delete (`listings_protect_active_orders`, repaired so it checks the request role rather than the function owner, `supabase/migrations/20260727000001_phase45c_protect_reserved_listing_identity.sql:36-65`); reservation ledger sync after every change (`phase45c_listing_reservation_sync`).
- Row-level security: owners manage their rows; signed-in users may read rows with status active. Public pages use the privileged client instead (see the permission notes in each contract above).
- Condition photos are a creation requirement only (see [[Tech-Module-Photos-Export]]).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Browse with no matches | 200, empty list | CONFIRMED `nextjs/src/app/api/listings/route.js:295-300` |
| Browse query fails | 200 with empty list (looks like an empty market) | CONFIRMED `nextjs/src/app/api/listings/route.js:301-304` |
| Owner lookup finds nothing | 200 with listing null (the only confirmed-absence signal) | CONFIRMED `nextjs/src/app/api/listings/route.js:55-64,88` |
| Owner lookup fails | 503 LISTING_LOOKUP_UNAVAILABLE (never shown as "not listed") | CONFIRMED `nextjs/src/app/api/listings/route.js:71-77` |
| Price filter or price sort | Every matching row is loaded and priced in the application; listings without a price are excluded when a range is set and sorted last otherwise | CONFIRMED `nextjs/src/app/api/listings/route.js:194-270` |
| Create with missing photo | 422 listing the cards without a photo | CONFIRMED `nextjs/src/app/api/listings/route.js:398-413` |
| Create for a card that already has a listing | The existing listing is replaced (upsert) | CONFIRMED `nextjs/src/app/api/listings/route.js:426-429` |
| Edit or delete while a non-final order holds the listing | Rejected by the trigger, shown as LISTING_RESERVED_BY_ORDER (409) | CONFIRMED `nextjs/src/lib/stockErrors.js:9` |
| Condition proof for an expired listing | 404 | CONFIRMED `nextjs/src/app/api/listings/[id]/condition-proof/route.js:31-37` |
| Seller popup | Name, member-since and seller id only; no payment details | CONFIRMED `nextjs/src/app/api/listings/[id]/seller/route.js:59-76` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Bazaar browse and filters | `app/bazaar/page.js` → `BazaarView` → `BazaarCard`, `FilterSheet`, `Sidebar` | `GET /api/listings`; filter lists are read on the server through `lib/listingsQueries` | `listings`, `library_cards`, `card_index`, price cache | `nextjs/scripts/phase46-test-listing-lookup-failclosed.mjs`, `nextjs/tests/bazaar-detail-passb.spec.js`; `GET /api/listings/facets` has no caller and no test |
| Card detail and seller choice | `BazaarDetailModal` | `GET /api/listings/card/[scryfallId]`, `GET /api/listings/[id]/seller`, `GET /api/listings/[id]/condition-proof`, `POST /api/pricing/batch` | `listings`, `profiles`, `card_photos` | `nextjs/scripts/phase29-test-quantity-validation.mjs` (card route), Bazaar specs |
| Home showcases | `app/page.js` → `HomeView` → `ShowcaseRow` → `BazaarCard` | `POST /api/pricing/batch`, `POST /api/cart` | same stock as the Bazaar | `nextjs/tests/home-bazaar-showcase-move.spec.js` |
| Offer a card (single) | `CardDetailModal` → `library-detail/ListingSection` | `GET /api/listings?library_card_id=…`, `POST/PATCH/DELETE /api/listings…` | `listings`, merchant profile gate | `nextjs/scripts/phase46-test-listing-lookup-failclosed.mjs`, `nextjs/tests/library-detail-passc.spec.js` |
| Bulk offer from the library | `LibraryView` | `POST /api/listings` (items form) | `listings`, `card_photos` | `nextjs/scripts/phase29-test-quantity-validation.mjs` |

## Test coverage
Presence only (CONFIRMED): the scripts and specs named above plus `supabase/tests/phase45c_protect_reserved_listing.sql`.

## Known gaps
- A relist or edit of one Claim Sale listing changes only that listing; it can fall out of step with its sale (INFERRED).
- Browse hides every failure behind an empty result.
- Compatibility fallbacks for missing columns remain in the code but are dead paths on the released schema (all those columns exist in the chain).
- Listings past `expires_at` stay `status = active` until a sweep runs; the browse routes filter by time, but the signed-in table policy and the single-card delete check look only at status (INFERRED consequence: a stale active row can still block deleting a card).

Related: [[Tech-Module-Claim-Sales]], [[Tech-Module-Cart-Checkout]], [[Tech-API-Reference]], [[Business-Requirements-Selling]].

## Sources
- `nextjs/src/app/api/listings/route.js:51`
- `nextjs/src/app/api/listings/route.js:64-108`
- `nextjs/src/app/api/listings/route.js:111-132`
- `nextjs/src/app/api/listings/route.js:225-305`
- `nextjs/src/app/api/listings/route.js:311`
- `nextjs/src/app/api/listings/route.js:318-362`
- `nextjs/src/app/api/listings/route.js:364-413`
- `nextjs/src/app/api/listings/route.js:415-456`
- `nextjs/src/lib/stockErrors.js:3-19`
- `supabase/migrations/20260716000000_phase39_orders.sql:218-240`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:761-811`
- `nextjs/src/app/api/listings/[id]/route.js:54`
- `nextjs/src/app/api/listings/[id]/route.js:62-64`
- `nextjs/src/app/api/listings/[id]/route.js:72-135`
- `nextjs/src/app/api/listings/[id]/route.js:137-173`
- `nextjs/src/app/api/listings/[id]/route.js:15`
- `nextjs/src/app/api/listings/[id]/route.js:31-41`
- `supabase/migrations/20260727000001_phase45c_protect_reserved_listing_identity.sql:36-65`
- `nextjs/src/app/api/listings/[id]/condition-proof/route.js:20`
- `nextjs/src/app/api/listings/[id]/condition-proof/route.js:31-58`
- `nextjs/src/app/api/listings/[id]/condition-proof/route.js:61-88`
- `nextjs/src/app/api/listings/[id]/seller/route.js:20`
- `nextjs/src/app/api/listings/[id]/seller/route.js:31-54`
- `nextjs/src/app/api/listings/[id]/seller/route.js:59-76`
- `nextjs/src/app/api/listings/card/[scryfallId]/route.js:17`
- `nextjs/src/app/api/listings/card/[scryfallId]/route.js:26-52`
- `nextjs/src/app/api/listings/card/[scryfallId]/route.js:61-80`
- `nextjs/src/app/api/listings/facets/route.js:18`
- `nextjs/src/lib/listingsQueries.js:29-74`
- `nextjs/src/lib/stockErrors.js:1-19`
- `nextjs/src/lib/listingsQueries.js:29-74`
- `supabase/migrations/20260716000000_phase39_orders.sql:218-266`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:761-811`
- `nextjs/src/components/BazaarView.js:170`
- `nextjs/src/components/library-detail/ListingSection.js`
