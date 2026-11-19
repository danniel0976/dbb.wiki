# Technical FSD — Auctions and whole-lot sales

**Released version (`main` 34cf0b6): backend only — no screen reaches it.** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Auctions]].

## Purpose and user-facing behaviour
The server side can run a timed auction of a whole lot of photographed cards: draft, publish, bids, optional buyout, one-time manual extension, optional soft-close extension, winner claim (24 hours after the end) and relisting. A lot is bought as one unit, unlike a Claim Sale. Reachability was traced: **no component, page or library outside the API folder refers to an auction** (CONFIRMED by search of `nextjs/src` excluding `app/api`), so there is no buyer or seller auction experience in this release. Statements in earlier notes that an auction discovery screen shipped are not supported by the pinned source.

## Components and libraries
None in the released screens. Only route handlers under `nextjs/src/app/api/auctions/` and database functions exist. The follow routes accept auctions as a target, again with no caller.

## API contracts
#### `GET /api/auctions`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `page`: integer >= 1, page size 20
  - `sort`: "new" (default: created in the last 12 hours), "expiring_12h" (ends between 1 and 12 hours from now), "expiring_soon" (ends within 1 hour)
  - `search`: title substring

**Response**
- `200`:
  - `auctions`:
    - item:
      - `id`: uuid
      - `title`: string
      - `seller_id`: uuid
      - `status`: "active"
      - `starting_bid_myr`: integer
      - `buyout_myr`: integer|null
      - `current_bid_myr`: integer|null
      - `bid_count`: integer
      - `bid_increment`: "any"|"1"|"5"|"10"
      - `duration_hours`: integer
      - `soft_close_enabled`: boolean
      - `expires_at`: ISO
      - `created_at`: ISO
      - `seller`:
        - `id`: uuid
        - `display_name`: string|null
      - `seller_name`: string|null
      - `lot_summary`:
        - `item_count`: integer
        - `total_quantity`: integer
        - `first_image_url`: string|null
        - `first_scryfall_id`: string|null
  - `total`: integer
  - `hasMore`: boolean
  - `page`: integer

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 503 | (empty list body) | query failure other than a missing table: body is {auctions: [], total: 0, hasMore: false, page} with status 503. |

**Effective permissions:** Session user; privileged read of active unexpired auctions only. Auction state is held by the database; every mutation is a service-only function. Clients can read only through this route. Draft and cancelled auctions are visible to their seller only.

**Depends on:** auctions (privileged select); profiles (display_name); auction_items, library_cards, card_index (lot summary)

**Known gaps:**
- No screen in the released application calls this route (CONFIRMED by search); the "new" sort hides auctions older than 12 hours from the list.

**Sources:** `nextjs/src/app/api/auctions/route.js:127`, `nextjs/src/app/api/auctions/route.js:137-157`, `nextjs/src/app/api/auctions/route.js:166-205`

#### `POST /api/auctions`
**Who can call:** session + complete seller payment profile. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `title`: string, normalised (NFKC, spaces collapsed, trimmed) 3..60 characters, no web address, phone number, handle, messaging-link or the words spam/scam/free/giveaway
  - `starting_bid_myr`: integer 1..99999
  - `bid_increment`: "any"|"1"|"5"|"10"
  - `duration_hours`: integer 1, 3, 6, 12 or 24
  - `buyout_myr`: integer, optional, > starting bid, <= 99999
  - `soft_close_enabled`: boolean, optional (default false)
  - `items`: array of 1..20 {library_card_id: UUID, quantity: integer 1..100}; distinct cards; total copies <= 100

**Response**
- `201`:
  - `auction`:
    - `id`: uuid
    - `title`: string
    - `seller_id`: uuid
    - `status`: "draft"
    - `starting_bid_myr`: integer
    - `buyout_myr`: integer|null
    - `bid_increment`: string
    - `duration_hours`: integer
    - `soft_close_enabled`: boolean
    - `soft_close_extension_minutes`: 0
    - `expires_at`: null
    - `created_at`: ISO
    - `published_at`: null
    - `original_expires_at`: null
    - `extension_minutes`: 0
    - `extended_at`: null
    - `current_bid_myr`: null
    - `bid_count`: 0
    - `seller`:
      - `id`: uuid
      - `display_name`: string|null
    - `seller_name`: string|null
    - `items`:
      - item:
        - `id`: uuid
        - `library_card_id`: uuid
        - `quantity`: integer
        - `card_name`: string
        - `scryfall_id`: string
        - `finish`: normal|foil|etched
        - `condition`: string|null
        - `set_code`: string|null
        - `set_name`: string|null
        - `collector_number`: string|null

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 422 | MERCHANT_PROFILE_REQUIRED / MERCHANT_PROFILE_UNAVAILABLE | payment gate (status 422 or 503). |
| 400 | Invalid JSON | body not JSON. |
| 422 | TITLE_NOT_ALLOWED | title rule failed. |
| 400 | STARTING_BID_INVALID / BID_INCREMENT_INVALID / DURATION_INVALID / BUYOUT_INVALID / SOFT_CLOSE_INVALID | field validation. |
| 400 | LOT_ITEM_COUNT_INVALID / LIBRARY_CARD_ID_INVALID / DUPLICATE_LOT_ITEM / INVALID_QUANTITY | item validation. |
| 422 | LOT_TOO_MANY_COPIES | more than 100 total copies. |
| 409 | CARD_UNAVAILABLE | a card is missing, not owned or quantity exceeds owned copies (body lists unavailable_items); the draft is deleted. |
| 422 | PHOTO_REQUIRED | a card has no photo (body lists missing_photos); the draft is deleted. |
| 403 | NOT_A_MERCHANT / MERCHANT_INCOMPLETE | function-level seller gate. |
| 409 | DUPLICATE_LOT_ITEM | unique violation inserting items. |
| 500 | Could not validate auction items / Could not load created auction | follow-up reads failed. |
| 500 | RPC_ERROR or the first word of the function message | unmapped function failure. |

**Effective permissions:** Session user; creation goes through the service-only create_auction_draft, then items are inserted with the privileged client after ownership and photo checks. Nothing is reserved until publication. Auction state is held by the database; every mutation is a service-only function. Clients can read only through this route. Draft and cancelled auctions are visible to their seller only.

**Depends on:** RPC create_auction_draft; library_cards, card_index, card_photos (privileged select); auction_items (privileged insert); auctions (privileged delete on failure)

**Known gaps:**
- Draft creation is several separate writes with compensating deletes; a crash between them can leave an empty draft (INFERRED).
- No screen in the released application calls this route.

**Sources:** `nextjs/src/app/api/auctions/route.js:207`, `nextjs/src/app/api/auctions/route.js:26-41`, `nextjs/src/app/api/auctions/route.js:70-105`, `nextjs/src/app/api/auctions/route.js:215-249`, `nextjs/src/app/api/auctions/route.js:251-281`, `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:99-133`

#### `GET /api/auctions/[id]`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id (UUID, versions 1-5)

**Response**
- `200`:
  - `auction fields`: id, title, seller_id, status, starting_bid_myr, buyout_myr, current_bid_myr, current_bid_id, bid_count, bid_increment, duration_hours, soft_close_enabled, soft_close_extension_minutes, expires_at, created_at, published_at, original_expires_at, extension_minutes, extended_at
  - `seller`:
    - `id`: uuid
    - `display_name`: string|null
  - `seller_name`: string|null
  - `items`:
    - item:
      - `library_card_id`: uuid|null
      - `quantity`: integer
      - `card_name`: string|null
      - `scryfall_id`: string|null
      - `finish`: normal|foil|etched
      - `condition`: string|null
      - `set_code`: string|null
      - `set_name`: string|null
      - `collector_number`: string|null
      - `image_uris`: object|null
  - `current_bid`:
    - `id`: uuid
    - `bidder_label`: "Bidder #n"
    - `amount_myr`: integer
    - `created_at`: ISO
  - `bid_history`: up to 10 newest-highest bids with masked bidder labels
  - `is_seller`: boolean
  - `is_following`: boolean
  - `min_next_bid_myr`: integer
  - `extension_minutes`: integer
  - `extended_at`: ISO|null
  - `original_expires_at`: ISO|null
  - `soft_close_enabled`: boolean
  - `soft_close_extension_minutes`: integer

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 503 | Auctions not yet available | missing table or column. |
| 404 | Auction not found | unknown id, or a draft/cancelled auction viewed by someone other than its seller. |
| 500 | Failed to load auction | other failure. |

**Effective permissions:** Session user; privileged read. Bid history is masked (bidder labels are positional); bidder ids are never returned. Auction state is held by the database; every mutation is a service-only function. Clients can read only through this route. Draft and cancelled auctions are visible to their seller only.

**Depends on:** auctions, auction_items, library_cards, card_index, auction_bids, follows, profiles (privileged selects)

**Known gaps:**
- min_next_bid_myr treats any increment other than "5" or "10" (including "any") as a step of 1; the function applies the same rule.
- No screen in the released application calls this route.

**Sources:** `nextjs/src/app/api/auctions/[id]/route.js:80`, `nextjs/src/app/api/auctions/[id]/route.js:87-97`, `nextjs/src/app/api/auctions/[id]/route.js:99-155`

#### `PATCH /api/auctions/[id]`
**Who can call:** session + owner (draft only). **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id
- `body_header`: any of title, starting_bid_myr, bid_increment, duration_hours, buyout_myr (null clears it), soft_close_enabled; same rules as creation
- `body_item`:
  - `action`: "add_item"|"remove_item"|"update_item"
  - `library_card_id`: UUID, required
  - `quantity`: integer 1..100, required except for remove_item

**Response**
- `200`: {}
- `note`: empty JSON object on success

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | ACTION_INVALID | unknown action. |
| 400 | A valid library_card_id is required / QUANTITY_INVALID / No fields to update | item or header validation. |
| 422 | TITLE_NOT_ALLOWED | title rule failed. |
| 400 | STARTING_BID_INVALID / BID_INCREMENT_INVALID / DURATION_INVALID / BUYOUT_INVALID / SOFT_CLOSE_INVALID | field validation. |
| 403 | NOT_OWNER / CARD_NOT_OWNED | function refusal. |
| 404 | AUCTION_NOT_FOUND | unknown auction. |
| 400 | TITLE_TOO_SHORT / TITLE_TOO_LONG / INVALID_INCREMENT / INVALID_DURATION / STARTING_BID_TOO_LOW / STARTING_BID_TOO_HIGH / BUYOUT_MUST_EXCEED_START / BUYOUT_TOO_HIGH / INVALID_QUANTITY | function validation. |
| 422 | PHOTO_REQUIRED | card without photo. |
| 409 | any other function code (AUCTION_NOT_DRAFT, DUPLICATE_LOT_ITEM, LOT_TOO_MANY_ITEMS, LOT_TOO_MANY_COPIES, LOT_ITEM_NOT_FOUND ...) | default status of the route for unlisted codes. |

**Effective permissions:** Session user; service-only draft functions that re-check ownership and that the auction is still a draft. Auction state is held by the database; every mutation is a service-only function. Clients can read only through this route. Draft and cancelled auctions are visible to their seller only.

**Depends on:** RPC update_auction_draft | add_auction_draft_item | remove_auction_draft_item | update_auction_draft_item; auctions, auction_items, library_cards, card_photos, card_index (inside the functions)

**Known gaps:**
- A published or finished auction returns 409 AUCTION_NOT_DRAFT. LOT_TOO_MANY_COPIES/ITEMS return 409 here but 422 from the create and publish routes (CONFIRMED status difference).

**Sources:** `nextjs/src/app/api/auctions/[id]/route.js:162`, `nextjs/src/app/api/auctions/[id]/route.js:49-78`, `nextjs/src/app/api/auctions/[id]/route.js:173-192`, `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:136-246`

#### `DELETE /api/auctions/[id]`
**Who can call:** session + owner (draft only). **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id

**Response**
- `200`: {}
- `note`: empty JSON object on success

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 503 | Auctions not yet available | missing table or column. |
| 500 | Could not load auction | read failed. |
| 404 | Auction not found | unknown id. |
| 409 | NOT_DRAFT | status is not draft. |
| 403 | NOT_OWNER | caller is not the seller. |
| 409 | AUCTION_ALREADY_PUBLISHED | the guarded delete matched no draft row. |

**Effective permissions:** Session user; the handler checks ownership and draft status, then deletes with the privileged client filtered on seller and draft status. Published auctions cannot be cancelled by a seller.

**Depends on:** auctions (privileged select, delete); cascade: auction_items, auction_bids

**Sources:** `nextjs/src/app/api/auctions/[id]/route.js:195`, `nextjs/src/app/api/auctions/[id]/route.js:201-211`, `supabase/migrations/20260724000000_phase45_auctions_expand.sql:191-192`

#### `POST /api/auctions/[id]/bid`
**Who can call:** session, not the seller. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id
- `body`:
  - `amount_myr`: integer >= 1 (whole ringgit), at most 99999 enforced by the function

**Response**
- `200`:
  - `result_code`: "BID_ACCEPTED" (default)
  - `current_bid_myr`: integer
  - `min_next_bid_myr`: integer
  - `expires_at`: ISO
  - `bid_count`: integer
  - `soft_close_extension_minutes`: integer
- `410`:
  - `result_code`: "AUCTION_ENDED"

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | AMOUNT_INVALID | not an integer >= 1. |
| 503 | Auctions not yet available | missing table. |
| 500 | Could not load auction | read failed. |
| 404 | Auction not found / AUCTION_NOT_FOUND | unknown id. |
| 403 | SELLER_CANNOT_BID | caller is the seller. |
| 409 | BID_TOO_LOW (adds min_next_bid_myr) / USE_BUYOUT / BID_CEILING / BID_TOO_HIGH | bid rules. |
| 410 | AUCTION_ENDED | auction no longer active or already past expiry (the function also settles it lazily). |
| 400 | any other function code | default status. |

**Effective permissions:** Session user; service-only place_auction_bid locks the auction row, applies the minimum rule (start bid, or current + step 1/5/10), handles lazy expiry and soft-close extension (+5 minutes while within 5 minutes of the end, capped at 15 minutes in total).

**Depends on:** RPC place_auction_bid; auctions (update denormalised bid state), auction_bids (insert), marketplace_card_reservations (released on empty expiry)

**Known gaps:**
- There is no limit on how many bids a user may place and a bidder can raise their own leading bid (CONFIRMED by absence).

**Sources:** `nextjs/src/app/api/auctions/[id]/bid/route.js:22`, `nextjs/src/app/api/auctions/[id]/bid/route.js:30-45`, `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:310-352`

#### `POST /api/auctions/[id]/buyout`
**Who can call:** session, not the seller. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id
- `body`:
  - `idempotency_key`: UUID
  - `pickup_location_id`: UUID of an active pickup location

**Response**
- `201`:
  - `orders`: one order for the whole lot with allocated line prices (same shape as checkout)
  - `idempotent_replay`: boolean
  - `payment_visibility`: "checkout_response_only"
- `410`:
  - `result_code`: "AUCTION_ENDED"
  - `error`: Auction has ended
- `headers`: Cache-Control: private, no-store, max-age=0

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Valid idempotency_key and pickup_location_id UUIDs are required | bad body. |
| 500 | Could not load auction | read failed. |
| 404 | Auction not found | unknown id. |
| 403 | SELLER_CANNOT_BUY | caller is the seller. |
| 422 | NO_BUYOUT_PRICE / BUYOUT_UNAVAILABLE | no buyout set. |
| 410 | AUCTION_ENDED | ended. |
| 500 | RESERVATION_TRANSFER_FAILED / unexpected result | internal failure. |
| 409 | IDEMPOTENCY_KEY_REUSED / CHECKOUT_CONFLICT / PICKUP_UNAVAILABLE / NOT_A_MERCHANT / ALLOCATION_TOO_SMALL / any other code | default status 409. |
| 500 | Orders were created, but payment details could not be displayed. | result assembly failed; replay with the same key. |

**Effective permissions:** Session user; service-only checkout_auction_buyout (final definition: idempotency contract migration) binds the key to action, buyer, auction and pickup location, then converts the auction reservations into an order reservation.

**Depends on:** RPC checkout_auction_buyout; checkout_requests, orders, order_items (auction_buyout lines), order_events, auctions, auction_items, marketplace_card_reservations; profiles (seller payment fields, privileged); storage bucket merchant-payment-qr (signed read)

**Known gaps:**
- Order lines store the lot price split by an equal-by-quantity allocation (one-sen floor); the whole-ringgit weight kept on each item is a ceiling snapshot, not an exact price.

**Sources:** `nextjs/src/app/api/auctions/[id]/buyout/route.js:43`, `nextjs/src/app/api/auctions/[id]/buyout/route.js:51-64`, `supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:16-91`

#### `POST /api/auctions/[id]/claim`
**Who can call:** session, the winner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id
- `body`:
  - `idempotency_key`: UUID
  - `pickup_location_id`: UUID of an active pickup location

**Response**
- `201`:
  - `orders`: one order for the whole lot at the winning bid (same shape as checkout)
  - `idempotent_replay`: boolean
  - `payment_visibility`: "checkout_response_only"
- `410`:
  - `result_code`: "CLAIM_WINDOW_EXPIRED"
  - `error`: Claim window has expired
- `headers`: Cache-Control: private, no-store, max-age=0

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Valid idempotency_key and pickup_location_id UUIDs are required | bad body. |
| 403 | NOT_WINNER | auction not in ended_pending_winner or caller is not the winner. |
| 404 | AUCTION_NOT_FOUND | unknown id. |
| 410 | AUCTION_ENDED / CLAIM_WINDOW_EXPIRED | claim window (24 hours after the end) passed; the auction becomes relist_available. |
| 409 | IDEMPOTENCY_KEY_REUSED / CHECKOUT_CONFLICT / PICKUP_UNAVAILABLE / NOT_A_MERCHANT / ALLOCATION_TOO_SMALL / RESERVATION_TRANSFER_FAILED / any other code | default status 409. |
| 500 | Orders were created, but payment details could not be displayed. | result assembly failed; replay with the same key. |

**Effective permissions:** Session user; service-only checkout_auction_claim verifies the caller is the recorded winner and the 24-hour window.

**Depends on:** RPC checkout_auction_claim; checkout_requests, orders, order_items (auction_bid lines), order_events, auctions, auction_items, marketplace_card_reservations; profiles (seller payment fields, privileged); storage bucket merchant-payment-qr (signed read)

**Known gaps:**
- Winners are determined only when something touches the auction (bid, buyout, claim) or the unscheduled settle_expired_auctions function runs.

**Sources:** `nextjs/src/app/api/auctions/[id]/claim/route.js:30`, `nextjs/src/app/api/auctions/[id]/claim/route.js:38-47`, `supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:93-165`

#### `POST /api/auctions/[id]/extend`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id
- `body`:
  - `extension_minutes`: 15, 30 or 60
  - `idempotency_key`: UUID

**Response**
- `200`:
  - `result_code`: "EXTENDED" (default)
  - `new_expires_at`: ISO
- `410`:
  - `result_code`: "AUCTION_ENDED"

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | EXTENSION_INVALID | minutes not 15/30/60. |
| 400 | A valid idempotency_key UUID is required | bad key. |
| 503 | Auctions not yet available | missing table. |
| 500 | Could not load auction | read failed. |
| 404 | Auction not found | unknown id. |
| 403 | NOT_OWNER | not the seller. |
| 410 | AUCTION_ENDED | not active or past expiry. |
| 409 | EXTENSION_ALREADY_USED | a different key after the one allowed extension. |
| 400 | INVALID_EXTENSION | function-level check. |
| 409 | any other code | default status. |

**Effective permissions:** Session user; service-only extend_auction allows one manual extension per auction; repeating the same key replays the stored result.

**Depends on:** RPC extend_auction (auctions update)

**Sources:** `nextjs/src/app/api/auctions/[id]/extend/route.js:13`, `nextjs/src/app/api/auctions/[id]/extend/route.js:21-34`, `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:439-459`

#### `POST /api/auctions/[id]/publish`
**Who can call:** session + owner + complete seller payment profile. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id

**Response**
- `200`:
  - `auction_id`: uuid
  - `expires_at`: ISO (publish time + duration; original_expires_at is set to the same value)
- `side_effect`: status becomes active; every lot card is reserved in the shared stock ledger

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 422 | MERCHANT_PROFILE_REQUIRED / MERCHANT_PROFILE_UNAVAILABLE | payment gate (422 or 503). |
| 403 | NOT_OWNER / NOT_A_MERCHANT / MERCHANT_INCOMPLETE / MERCHANT_PROFILE_REQUIRED | function-level gate. |
| 404 | AUCTION_NOT_FOUND | unknown id. |
| 422 | NO_LOT_ITEMS / EMPTY_LOT / LOT_TOO_MANY_ITEMS / LOT_TOO_MANY_COPIES / PHOTO_REQUIRED | lot rules (PHOTO_REQUIRED adds missing_photos). |
| 400 | TITLE_TOO_SHORT ... INVALID_QUANTITY | validation codes listed in the route. |
| 409 | AUCTION_NOT_DRAFT / ALREADY_PUBLISHED / DUPLICATE_LOT_ITEM / RESERVATION_CONFLICT / LOT_UNAVAILABLE / CARD_UNAVAILABLE / RESERVATION_TRANSFER_FAILED | state or stock conflict (LOT_UNAVAILABLE adds unavailable_items). |
| 500 | any other code | unmapped function failure. |

**Effective permissions:** Session user; service-only publish_auction locks the lot cards in a fixed order, checks stock against all reservations, snapshots card details and creates the reservations.

**Depends on:** RPC publish_auction; auctions, auction_items, library_cards, card_photos, card_index, marketplace_card_reservations

**Sources:** `nextjs/src/app/api/auctions/[id]/publish/route.js:34`, `nextjs/src/app/api/auctions/[id]/publish/route.js:10-18`, `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:249-308`

#### `POST /api/auctions/[id]/relist`
**Who can call:** session + owner + complete seller payment profile. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: auction id (an expired or relist_available auction)
- `body`:
  - `duration_hours`: 1, 3, 6, 12 or 24

**Response**
- `201`:
  - `result_code`: "RELISTED" (default)
  - `new_auction_id`: uuid
  - `expires_at`: ISO|null

| Status | Code or message | When |
|---|---|---|
| 400 | Invalid auction id | not a UUID. |
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 422 | MERCHANT_PROFILE_REQUIRED / MERCHANT_PROFILE_UNAVAILABLE | payment gate. |
| 400 | Invalid JSON | body not JSON. |
| 400 | DURATION_INVALID / INVALID_DURATION | bad duration. |
| 403 | NOT_OWNER / NOT_A_MERCHANT / MERCHANT_INCOMPLETE | function gate. |
| 404 | AUCTION_NOT_FOUND | unknown id. |
| 409 | LOT_UNAVAILABLE (adds unavailable_items) / AUCTION_NOT_RELISTABLE / any other code | default status 409. |

**Effective permissions:** Session user; service-only relist_auction re-validates every lot card (owned, quantity, photo, not otherwise reserved) and creates a new active auction that reserves the same cards.

**Depends on:** RPC relist_auction; auctions, auction_items, library_cards, card_photos, card_index, marketplace_card_reservations

**Known gaps:**
- The relisted auction is published immediately; it skips the draft stage.

**Sources:** `nextjs/src/app/api/auctions/[id]/relist/route.js:14`, `nextjs/src/app/api/auctions/[id]/relist/route.js:24-44`, `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:461-497`

## Data, constraints and dependencies
- `auctions` (25 columns), `auction_items` (13), `auction_bids` (5), plus the shared `marketplace_card_reservations` (6) and auction-aware columns on `order_items` (`price_source`, `auction_id`, `auction_item_id`, `finish`) and `follows.auction_id` (see [[Tech-Data-Dictionary]]).
- Status values: draft, active, ended_sold, ended_pending_winner, expired, relist_available, cancelled (cancelled is not reachable by sellers). Bid increment any, 1, 5 or 10; duration 1, 3, 6, 12 or 24 hours; extension minutes 0, 15, 30 or 60; soft-close total 0, 5, 10 or 15 minutes; title 3 to 60 characters; amounts whole ringgit from 1 (`supabase/migrations/20260724000000_phase45_auctions_expand.sql:139-183`).
- Guarded schema changes: `order_items.price_source`, `auction_id` and `auction_item_id` are added inside a conditional `DO` block (`supabase/migrations/20260724000000_phase45_auctions_expand.sql:314-391`), and `auction_items.foil` is dropped while `auction_items.finish` and `order_items.finish` are added in another (`supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:6-47`). Both are counted in [[Tech-Data-Dictionary]].
- Permissions: auctions are readable by everyone except drafts and cancelled rows (and sellers see their own drafts); `auction_items` follow the same visibility for signed-in users; `auction_bids` and the reservation table have no client access at all; every write goes through the service-only functions (`supabase/migrations/20260724000000_phase45_auctions_expand.sql:400-463`).
- Functions (all service only): `create_auction_draft`, `update_auction_draft`, `add_auction_draft_item`, `remove_auction_draft_item`, `update_auction_draft_item`, `publish_auction`, `place_auction_bid`, `checkout_auction_buyout`, `checkout_auction_claim`, `extend_auction`, `relist_auction`, `settle_expired_auctions`, `phase45_allocate_auction_lines`. Checkout idempotency keys are bound to action, buyer, auction and pickup location by the final definitions (`supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:8-165`).
- Allocation: the winning amount is split across lot lines by quantity in sen, with a one-sen floor per line and the remainder placed on the first line; the whole-ringgit weight kept on each item is a rounded-up snapshot (`supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:62-96`).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Draft | No stock reserved; only the seller can read it | CONFIRMED `nextjs/src/app/api/auctions/[id]/route.js:95-97` |
| Publish | Locks lot cards in id order, checks stock against all reservations, snapshots card details, reserves, sets expiry and original expiry | CONFIRMED `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:249-308` |
| Bid below the minimum | 409 BID_TOO_LOW with the minimum | CONFIRMED `nextjs/src/app/api/auctions/[id]/bid/route.js:42-44` |
| Bid at or above the buyout price | 409 USE_BUYOUT | CONFIRMED `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:345` |
| Bid within 5 minutes of the end with soft close | End moves out 5 minutes, up to a 15-minute total | CONFIRMED `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:347-350` |
| Auction past its end when touched | Settled lazily: no bids means expired and reservations released; otherwise ended_pending_winner for the top bidder | CONFIRMED `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:323-333` |
| Winner does not claim within 24 hours | relist_available (set on the next claim attempt, or by settle_expired_auctions) | CONFIRMED `supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:131-139` |
| Published auction DELETE | 409 NOT_DRAFT; sellers cannot cancel | CONFIRMED `nextjs/src/app/api/auctions/[id]/route.js:207` |
| Seller bids or buys own lot | 403 | CONFIRMED `nextjs/src/app/api/auctions/[id]/bid/route.js:38` |
| Bid history | Top 10 amounts with positional labels (Bidder #1, #2); bidder ids are not returned | CONFIRMED `nextjs/src/app/api/auctions/[id]/route.js:126-137` |
| Seller cancels the resulting order | Auction becomes relist_available | CONFIRMED `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:92-96` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| (none) | no screen or component | all 11 auction method-routes have no caller | the functions above | no test file mentions an auction route path; the functions are covered by `supabase/tests/phase45_rpcs.sql`, `supabase/tests/phase45_concurrent.sql`, `supabase/tests/phase45_foundation.sql` and `nextjs/scripts/phase45c-runtime-auction-concurrency.mjs` |
| Order consequences | `OrdersView` shows the resulting orders like any other | `GET /api/orders` | `orders`, `order_items` | `nextjs/scripts/phase45c-test-transition-order-upgrade.mjs` |

## Test coverage
Presence only (CONFIRMED): `supabase/tests/phase45_foundation.sql`, `supabase/tests/phase45_rpcs.sql`, `supabase/tests/phase45_concurrent.sql`, `nextjs/scripts/phase45c-test-auction-concurrency-contract.mjs`, `nextjs/scripts/phase45c-runtime-auction-concurrency.mjs`.

## Known gaps
- No user interface; the feature cannot be used by sellers or buyers of the released app. It stays "partial" (assumption A6 in [[Open-Decisions]]).
- `settle_expired_auctions` is called by nothing in the repository (no route, script or schedule); settlement happens only when someone bids, buys out or claims.
- Title filtering (web addresses, phone numbers, handles, some words) exists only for auctions; Singles and Claim Sale titles have different rules ([[Tech-Module-Claim-Sales]]).
- LOT_TOO_MANY_COPIES returns 422 from create and publish but 409 from the draft edit route.
- The partial draft creation path (several writes with compensating deletes) can leave an empty draft after a crash (INFERRED).

Related: [[Tech-Module-Orders]], [[Tech-Module-Follows]], [[Business-Requirements-Buying]].

## Sources
- `nextjs/src/app/api/auctions/route.js:127`
- `nextjs/src/app/api/auctions/route.js:137-157`
- `nextjs/src/app/api/auctions/route.js:166-205`
- `nextjs/src/app/api/auctions/route.js:207`
- `nextjs/src/app/api/auctions/route.js:26-41`
- `nextjs/src/app/api/auctions/route.js:70-105`
- `nextjs/src/app/api/auctions/route.js:215-249`
- `nextjs/src/app/api/auctions/route.js:251-281`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:99-133`
- `nextjs/src/app/api/auctions/[id]/route.js:80`
- `nextjs/src/app/api/auctions/[id]/route.js:87-97`
- `nextjs/src/app/api/auctions/[id]/route.js:99-155`
- `nextjs/src/app/api/auctions/[id]/route.js:162`
- `nextjs/src/app/api/auctions/[id]/route.js:49-78`
- `nextjs/src/app/api/auctions/[id]/route.js:173-192`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:136-246`
- `nextjs/src/app/api/auctions/[id]/route.js:195`
- `nextjs/src/app/api/auctions/[id]/route.js:201-211`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:191-192`
- `nextjs/src/app/api/auctions/[id]/bid/route.js:22`
- `nextjs/src/app/api/auctions/[id]/bid/route.js:30-45`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:310-352`
- `nextjs/src/app/api/auctions/[id]/buyout/route.js:43`
- `nextjs/src/app/api/auctions/[id]/buyout/route.js:51-64`
- `supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:16-91`
- `nextjs/src/app/api/auctions/[id]/claim/route.js:30`
- `nextjs/src/app/api/auctions/[id]/claim/route.js:38-47`
- `supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:93-165`
- `nextjs/src/app/api/auctions/[id]/extend/route.js:13`
- `nextjs/src/app/api/auctions/[id]/extend/route.js:21-34`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:439-459`
- `nextjs/src/app/api/auctions/[id]/publish/route.js:34`
- `nextjs/src/app/api/auctions/[id]/publish/route.js:10-18`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:249-308`
- `nextjs/src/app/api/auctions/[id]/relist/route.js:14`
- `nextjs/src/app/api/auctions/[id]/relist/route.js:24-44`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:461-497`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:32-463`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:1-585`
- `supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:8-165`
- `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:92-96`
