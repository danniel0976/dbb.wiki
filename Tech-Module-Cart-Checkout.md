# Technical FSD — Cart and checkout

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Cart-Checkout]].

## Purpose and user-facing behaviour
A buyer collects intended quantities in a cart (a non-reserving wish list), sees changes in availability and price, then checks out. Checkout creates one pickup order per seller in a single transaction; payment is manual and the seller's payment instructions are shown only in the checkout response.

## Components and libraries
- Screen: `nextjs/src/app/cart/page.js`; component `nextjs/src/components/CartView.js`; badge in `DBBNav.js` via `nextjs/src/lib/cartBadge.mjs`; retry key from `nextjs/src/lib/clientUuid.mjs`.
- Add-to-cart entry points: `BazaarView`, `HomeView`, `ClaimSaleInspector`.
- Pricing helper `nextjs/src/lib/pricingCache.js`.

## API contracts
#### `GET /api/cart`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `items`:
    - item:
      - `id`: cart item id
      - `created_at`: ISO
      - `updated_at`: ISO
      - `listing_id`: uuid|null
      - `listing_status`: string|null
      - `requested_quantity`: integer
      - `available_quantity`: integer
      - `cart_version`: integer
      - `availability_state`: available|reduced|unavailable|expired|claim_sale_ended|price_unavailable
      - `is_available`: boolean (true only when available)
      - `multiplier`: number|null
      - `seller_id`: uuid|null
      - `seller_name`: string|null
      - `claim_sale`:
        - `id`: uuid
        - `title`: string
      - `library_card`:
        - `id`: uuid
        - `scryfall_id`: string
        - `foil`: string
        - `condition`: string
        - `card_index`: object|null
      - `ckd_usd`: number|null
      - `unit_myr`: number|null
      - `line_myr`: number|null
      - `quantity`: integer (legacy: available copies)
      - `myr_price`: number|null (legacy)
  - `total_units`: integer
- `missing_table`:
  - `items`: []
  - `total_units`: 0

| Status | Code or message | When |
|---|---|---|
| 401 | AUTH_REQUIRED | No valid signed-in session (cart family returns this code in the error field). |
| 503 | Could not load cart | query failed for a reason other than a missing table or column. |

**Effective permissions:** Session user. The read uses the privileged client but is filtered to the caller cart items; a bounded expiry reconciliation (200 listings or sales) runs first through the service-only phase45c_reconcile_expired_listings, so this GET writes.

**Depends on:** RPC phase45c_reconcile_expired_listings; cart_items (privileged select, own rows); listings, claim_sales, library_cards, card_index (joins); profiles (display_name); storage price cache

**Known gaps:**
- The privileged read exposes seller display names and listing ids to the buyer by design.

**Sources:** `nextjs/src/app/api/cart/route.js:41`, `nextjs/src/app/api/cart/route.js:50-81`, `nextjs/src/app/api/cart/route.js:83-130`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:178-214`

#### `POST /api/cart`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `listing_id`: UUID (versions 1-5), required
  - `quantity`: integer 1..9999, default 1

**Response**
- `201`:
  - `item`: cart row (id, user_id, listing_id, quantity, version, created_at, updated_at)
  - `already_in_cart`: False
  - `available_quantity`: integer
- `200_existing`:
  - `item`: existing row
  - `already_in_cart`: True
  - `code`: ALREADY_IN_CART
  - `available_quantity`: integer

| Status | Code or message | When |
|---|---|---|
| 401 | AUTH_REQUIRED | No valid signed-in session (cart family returns this code in the error field). |
| 400 | Invalid JSON | body not JSON. |
| 400 | INVALID_QUANTITY | listing_id not a UUID, or quantity not an integer 1..9999. |
| 403 | OWN_LISTING / LISTING_CARD_OWNER_MISMATCH | buyer owns the listing, or card and listing owners differ. |
| 404 | LISTING_NOT_FOUND | unknown listing. |
| 409 | LISTING_UNAVAILABLE / CLAIM_SALE_ENDED / INSUFFICIENT_STOCK / CART_ITEM_CHANGED | stock or lifecycle conflict (INSUFFICIENT_STOCK adds details {requested, available}). |
| 503 | CART_UNAVAILABLE | any other database error. |

**Effective permissions:** Session user; the write is made by the service-only phase45c_cart_add on behalf of the authenticated buyer id. Direct cart inserts by signed-in users are revoked in the final chain.

**Depends on:** RPC phase45c_cart_add (cart_items insert; locks listing, claim sale, library card, reservation)

**Sources:** `nextjs/src/app/api/cart/route.js:133`, `nextjs/src/app/api/cart/route.js:136-147`, `nextjs/src/app/api/cart/route.js:15-33`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:216-272`, `supabase/migrations/20260726000001_phase45c_cart_hardening_contract.sql:6-12`

#### `PATCH /api/cart/[id]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: cart item id (UUID; a malformed id returns 404)
- `body`:
  - `quantity`: integer 1..9999
  - `expected_version`: integer >= 1 (the version last seen)

**Response**
- `200`:
  - `item`: updated or unchanged row
  - `available_quantity`: integer
  - `idempotent_replay`: true when the stale version already has the requested quantity

| Status | Code or message | When |
|---|---|---|
| 401 | AUTH_REQUIRED | No valid signed-in session (cart family returns this code in the error field). |
| 404 | CART_ITEM_NOT_FOUND | malformed id or not the caller item. |
| 400 | Invalid JSON | body not JSON. |
| 400 | INVALID_QUANTITY | quantity or expected_version invalid. |
| 409 | CART_ITEM_CHANGED | version differs and the quantity differs (body current = {id, quantity, version}). |
| 409 | LISTING_UNAVAILABLE / CLAIM_SALE_ENDED / INSUFFICIENT_STOCK / LISTING_CARD_OWNER_MISMATCH | lifecycle or stock conflict. |
| 404 | LISTING_NOT_FOUND | listing gone. |
| 503 | CART_UNAVAILABLE | other database error. |

**Effective permissions:** Session user; service-only phase45c_cart_update scoped to the buyer id.

**Depends on:** RPC phase45c_cart_update (cart_items update with version increment)

**Sources:** `nextjs/src/app/api/cart/[id]/route.js:34`, `nextjs/src/app/api/cart/[id]/route.js:12-26`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:274-329`

#### `DELETE /api/cart/[id]`
**Who can call:** session + owner. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: cart item id (a malformed id returns success without any call)

**Response**
- `200`:
  - `success`: True

| Status | Code or message | When |
|---|---|---|
| 401 | AUTH_REQUIRED | No valid signed-in session (cart family returns this code in the error field). |
| 503 | CART_UNAVAILABLE | database error. |

**Effective permissions:** Session user; service-only phase45c_cart_delete scoped to the buyer id; deleting an unknown id still returns success.

**Depends on:** RPC phase45c_cart_delete (cart_items delete)

**Sources:** `nextjs/src/app/api/cart/[id]/route.js:55`, `nextjs/src/app/api/cart/[id]/route.js:59-64`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:331-339`

#### `GET /api/cart/count`
**Who can call:** optional session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `count`: integer: sum of quantities in the caller cart; 0 when anonymous or on any error

| Status | Code or message | When |
|---|---|---|
| 200 | no error status | every failure degrades to an empty successful result; this route never returns an error status. |

**Effective permissions:** Anonymous callers get count 0; signed-in callers read their own cart rows under RLS (cart_items_select_own).

**Depends on:** cart_items (select quantity, own rows)

**Known gaps:**
- Errors are hidden as a count of zero.

**Sources:** `nextjs/src/app/api/cart/count/route.js:7`, `nextjs/src/app/api/cart/count/route.js:12-26`

#### `GET /api/checkout`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `locations`:
    - item:
      - `id`: uuid
      - `slug`: string
      - `name`: string
      - `address`: string
      - `operating_notes`: string|null
      - `is_default`: boolean
- `headers`: Cache-Control: private, no-store, max-age=0

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | no session. |
| 503 | Checkout is not configured yet | pickup location read failed. |

**Effective permissions:** Session user; privileged read of active pickup locations (direct table reads are also allowed to signed-in users by policy).

**Depends on:** pickup_locations (privileged select where active)

**Sources:** `nextjs/src/app/api/checkout/route.js:119`, `nextjs/src/app/api/checkout/route.js:122-130`, `supabase/migrations/20260716000000_phase39_orders.sql:191-192`

#### `POST /api/checkout`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `idempotency_key`: UUID (versions 1-5), required
  - `pickup_location_id`: UUID of an active location, required
  - `items`: array of 1..100 {cart_item_id: UUID, quantity: integer 1..9999}, no duplicate cart items; must match the whole current cart exactly

**Response**
- `201`:
  - `orders`:
    - item:
      - `id`: uuid
      - `buyer_id`: uuid
      - `seller_id`: uuid
      - `pickup_location_id`: uuid
      - `status`: "awaiting_payment"
      - `currency`: "MYR"
      - `total_myr`: number
      - `created_at`: ISO
      - `pickup_locations`:
        - `name`: string
        - `address`: string
        - `operating_notes`: string|null
      - `order_items`:
        - item:
          - `id`: uuid
          - `quantity`: integer
          - `unit_myr`: number
          - `line_myr`: number
          - `card_name`: string
          - `set_code`: string|null
          - `set_name`: string|null
          - `collector_number`: string|null
          - `foil`: string
          - `condition`: string
      - `payment`:
        - `seller_name`: string
        - `bank_name`: string
        - `account_name`: string
        - `account_number`: string|null
        - `duitnow_id`: string|null
        - `payment_instructions`: string|null
        - `bank_qr_url`: string|null
        - `tng_qr_url`: string|null
        - `qr_expires_in_seconds`: 300
  - `idempotent_replay`: boolean
  - `payment_visibility`: "checkout_response_only"
- `headers`: Cache-Control: private, no-store, max-age=0

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | no session. |
| 400 | Invalid JSON | body not JSON. |
| 400 | A valid idempotency_key UUID is required | bad key. |
| 400 | A valid pickup_location_id UUID is required | bad location. |
| 400 | CART_SNAPSHOT_INVALID | items missing, over 100, duplicate, malformed, or not equal to the current cart (conflicts listed). |
| 409 | IDEMPOTENCY_KEY_REUSED | completed key with a different request fingerprint. |
| 409 | Pickup location is unavailable | location inactive or unknown. |
| 503 | Current prices are temporarily unavailable. Checkout was not created. | price cache unavailable. |
| 400 | Cart is empty | no cart rows. |
| 400 | Checkout is limited to 100 cart items | cart over 100. |
| 503 | Could not revalidate cart | cart read failed. |
| 409 | Checkout conflicts must be resolved before ordering | per-line conflicts: missing, own listing, inactive, expired, sale ended, insufficient quantity, price unavailable. |
| 409 | One or more sellers cannot accept payment yet | incomplete seller payment profile (seller_ids listed). |
| 503 | Could not verify seller payment profiles | read failed. |
| 400 | INVALID_QUANTITY / CART_SNAPSHOT_INVALID | raised by the database function. |
| 503 | PRICE_UNAVAILABLE | trusted price rejected by the function. |
| 409 | OWN_LISTING / LISTING_NOT_FOUND / LISTING_UNAVAILABLE / CLAIM_SALE_ENDED / INSUFFICIENT_STOCK / CART_ITEM_CHANGED / CART_STALE / PICKUP_UNAVAILABLE / SELLER_INELIGIBLE / LISTING_CARD_OWNER_MISMATCH / RESERVATION_DRIFT / CHECKOUT_IN_PROGRESS / IDEMPOTENCY_KEY_REUSED / CHECKOUT_CONFLICT | other function failures; unknown messages map to CHECKOUT_CONFLICT. |
| 500 | CHECKOUT_RESULT_UNAVAILABLE | orders were created but the response could not be assembled (retry with the same key to replay). |
| 500 | Checkout returned no orders | empty result from the function. |

**Effective permissions:** Session user. The privileged client revalidates the buyer own cart, then calls the service-only checkout_orders, which locks listings, claim sales, cards and reservations and re-checks everything. Seller payment details are returned only in this response (no-store).

**Depends on:** checkout_requests (privileged select; function insert/update); pickup_locations; cart_items, listings, claim_sales, library_cards, card_index (joins); profiles (seller payment fields, privileged); RPC checkout_orders (5 arguments, final definition); orders, order_items, order_events (function writes); marketplace_card_reservations; storage bucket merchant-payment-qr (signed read); storage price cache

**Known gaps:**
- The function inserts order_items.foil but not order_items.finish, so single-listing order lines keep the default finish "normal" even for foil cards (CONFIRMED by the column list; downstream effect INFERRED).
- The same-key replay path trusts the stored fingerprint; a retry after commit returns the original orders.

**Sources:** `nextjs/src/app/api/checkout/route.js:133`, `nextjs/src/app/api/checkout/route.js:141-156`, `nextjs/src/app/api/checkout/route.js:162-186`, `nextjs/src/app/api/checkout/route.js:195-262`, `nextjs/src/app/api/checkout/route.js:264-298`, `nextjs/src/app/api/checkout/route.js:48-66`, `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:362-604`

## Data, constraints and dependencies
- `cart_items` (7 columns): buyer, listing, quantity 1 to 9999, version (increments on change), timestamps; unique per buyer and listing. After the contract migration clients can only read their own rows; every change goes through service-only functions (`supabase/migrations/20260726000001_phase45c_cart_hardening_contract.sql:6-12`).
- `checkout_requests` (9 columns): buyer, idempotency key (unique per buyer), status (processing, completed), order ids, request fingerprint, result code. Row-level security is on with no policy, so only the service role reaches it.
- `orders` (16 columns), `order_items` (20 columns), `order_events`, `pickup_locations` (see [[Tech-Data-Dictionary]]).
- `checkout_orders` (5-argument form is the real one; the 4-argument form delegates to it with quantity 1) locks, in this order: buyer, claim-sale child listings then parents, listings, library cards, reservations, cart rows. It rechecks status, expiry, claim-sale state, stock, ownership, seller payment profile, price format and multiplier equality, then moves the reserved copies from the listing to the order (`supabase/migrations/20260726000000_phase45c_cart_hardening.sql:362-604`).
- Idempotency: the fingerprint is computed by the route as a hash over buyer, pickup location and the sorted (cart item, quantity) pairs; the same key with a different fingerprint fails with IDEMPOTENCY_KEY_REUSED (`nextjs/src/app/api/checkout/route.js:39-46,168-170`).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Add an item already in the cart | 200 ALREADY_IN_CART, no second row | CONFIRMED `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:252-259` |
| Buyer owns the listing | 403 OWN_LISTING | CONFIRMED `nextjs/src/app/api/cart/route.js:23-33` |
| Quantity above stock | 409 INSUFFICIENT_STOCK with requested and available | CONFIRMED `nextjs/src/app/api/cart/route.js:29-31` |
| Cart changed since last seen | 409 CART_ITEM_CHANGED with the current values | CONFIRMED `nextjs/src/app/api/cart/[id]/route.js:19-21` |
| Checkout body does not match the whole current cart | 400 CART_SNAPSHOT_INVALID with the conflicting lines | CONFIRMED `nextjs/src/app/api/checkout/route.js:214-221` |
| A line is expired, ended, short or unpriced | 409 with per-line reasons; nothing is created | CONFIRMED `nextjs/src/app/api/checkout/route.js:223-262` |
| Seller payment profile incomplete | 409 listing the sellers | CONFIRMED `nextjs/src/app/api/checkout/route.js:264-277` |
| Same key and same cart | Original orders replayed (`idempotent_replay` true) | CONFIRMED `nextjs/src/app/api/checkout/route.js:171-178` |
| Two buyers race for the last copy | The database locks decide; one succeeds, the other gets INSUFFICIENT_STOCK or LISTING_UNAVAILABLE | CONFIRMED lock design; behaviour under load UNKNOWN |
| Cart GET | Runs the bounded expiry sweep first (writes) | CONFIRMED `nextjs/src/app/api/cart/route.js:53` |
| Response lost after commit | Retry with the same key replays the orders | CONFIRMED |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Add to cart | `BazaarView`, `HomeView`, `ClaimSaleInspector` | `POST /api/cart` | RPC `phase45c_cart_add` | `nextjs/scripts/phase45c-test-cart-contract.mjs`, `supabase/tests/phase45c_cart_hardening.sql` |
| Cart page | `app/cart/page.js` → `CartView` | `GET /api/cart`, `PATCH/DELETE /api/cart/[id]` | RPCs `phase45c_cart_update`, `phase45c_cart_delete`, `phase45c_reconcile_expired_listings` | `nextjs/scripts/phase45c-test-cart-hardening-repair.mjs`, `nextjs/scripts/phase45c-runtime-cart-uat.mjs` |
| Cart badge | `DBBNav` | `GET /api/cart/count` | `cart_items` | none found |
| Checkout | `CartView` | `GET /api/checkout` (pickup choices), `POST /api/checkout` | RPC `checkout_orders` (5 arguments), `checkout_requests`, `orders`, `order_items` | `nextjs/scripts/phase39-test-checkout-orders.mjs`, `nextjs/scripts/phase45c-runtime-cart-uat.mjs` |

## Test coverage
Presence only (CONFIRMED): `nextjs/scripts/phase45c-test-cart-contract.mjs`, `nextjs/scripts/phase45c-test-cart-hardening-repair.mjs`, `nextjs/scripts/phase45c-runtime-cart-uat.mjs`, `nextjs/scripts/phase39-test-checkout-orders.mjs`, `supabase/tests/phase45c_cart_hardening.sql`, `nextjs/tests/phase45c-claim-sale-uat.spec.js`.

## Known gaps
- Single-listing order lines are inserted with `foil` and `condition` but without `finish`, so `order_items.finish` keeps its default "normal" even for foil cards, while auction lines set it properly (CONFIRMED column lists; reporting impact INFERRED).
- The checkout response and the order list read the `foil` column, while the auction buyout and claim responses read `finish`, so the two paths describe finish through different columns of the same table.
- Exact behaviour under heavy contention is UNKNOWN; correctness rests on the lock order and the runtime tests.
- Unknown database messages map to CHECKOUT_CONFLICT (409), which can hide a real server fault.

Related: [[Tech-Module-Orders]], [[Tech-Module-Listings]], [[Tech-Module-Pricing]], [[Business-Requirements-Buying]].

## Sources
- `nextjs/src/app/api/cart/route.js:41`
- `nextjs/src/app/api/cart/route.js:50-81`
- `nextjs/src/app/api/cart/route.js:83-130`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:178-214`
- `nextjs/src/app/api/cart/route.js:133`
- `nextjs/src/app/api/cart/route.js:136-147`
- `nextjs/src/app/api/cart/route.js:15-33`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:216-272`
- `supabase/migrations/20260726000001_phase45c_cart_hardening_contract.sql:6-12`
- `nextjs/src/app/api/cart/[id]/route.js:34`
- `nextjs/src/app/api/cart/[id]/route.js:12-26`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:274-329`
- `nextjs/src/app/api/cart/[id]/route.js:55`
- `nextjs/src/app/api/cart/[id]/route.js:59-64`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:331-339`
- `nextjs/src/app/api/cart/count/route.js:7`
- `nextjs/src/app/api/cart/count/route.js:12-26`
- `nextjs/src/app/api/checkout/route.js:119`
- `nextjs/src/app/api/checkout/route.js:122-130`
- `supabase/migrations/20260716000000_phase39_orders.sql:191-192`
- `nextjs/src/app/api/checkout/route.js:133`
- `nextjs/src/app/api/checkout/route.js:141-156`
- `nextjs/src/app/api/checkout/route.js:162-186`
- `nextjs/src/app/api/checkout/route.js:195-262`
- `nextjs/src/app/api/checkout/route.js:264-298`
- `nextjs/src/app/api/checkout/route.js:48-66`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:362-604`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:8-29,216-339,362-642`
- `supabase/migrations/20260726000001_phase45c_cart_hardening_contract.sql:6-14`
- `supabase/migrations/20260716000000_phase39_orders.sql:83-141`
- `nextjs/src/components/CartView.js`
