# Technical FSD — API error catalog

**Released version (`main` 34cf0b6).** Every status and code below is read from the route handlers and the helper mappings; none was observed live. The table is generated from `API-Contract-Verification.json`. For the route that raises each code see the module pages.

## How codes reach the caller
1. **Handler checks** return a fixed text or code with a fixed status (for example 400 for a bad field, 401 for no session).
2. **Stock helper** `stockError` maps database messages to stable codes for listing, Claim Sale and related writes. Anything it does not recognise becomes the route's own fallback code with status 500. Database text is logged, not returned.
3. **Family helpers** in the cart, checkout, order and auction routes search the database message for known codes (substring match) or take the first word of the message. These produce the codes and statuses in the tables below.
4. **Fail-soft reads** return an empty successful body instead of an error; they have no error status.

## Stock helper mapping (`stockError`)
| Database message contains | Code returned | Status |
|---|---|---|
| LISTING_CARD_OWNER_MISMATCH | LISTING_OWNERSHIP_CONFLICT | 409 |
| RESERVATION_DRIFT | STOCK_STATE_CONFLICT | 409 |
| LISTING_UNAVAILABLE | LISTING_UNAVAILABLE | 409 |
| Listing is reserved by an active order | LISTING_RESERVED_BY_ORDER | 409 |
| CLAIM_SALE_NOT_ACTIVE | CLAIM_SALE_NOT_ACTIVE | 409 |
| CLAIM_SALE_ENDED | CLAIM_SALE_ENDED | 409 |
| LISTING_CONFLICT or database code 23505 | LISTING_CONFLICT | 409 |
| anything else | the route fallback (LISTING_CREATE_FAILED, LISTING_UPDATE_FAILED, LISTING_DELETE_FAILED, CLAIM_SALE_CREATE_FAILED, CLAIM_SALE_LISTINGS_FAILED, CLAIM_SALE_EDIT_FAILED, CLAIM_SALE_CANCEL_FAILED) | 500 (503 for CLAIM_SALE_LISTINGS_FAILED) |

CONFIRMED `nextjs/src/lib/stockErrors.js:3-19`.

## Cart family
Codes searched in the message: INVALID_QUANTITY, OWN_LISTING, LISTING_NOT_FOUND, LISTING_UNAVAILABLE, CLAIM_SALE_ENDED, INSUFFICIENT_STOCK, LISTING_CARD_OWNER_MISMATCH, CART_ITEM_CHANGED, CART_ITEM_NOT_FOUND. Status: 403 for OWN_LISTING and LISTING_CARD_OWNER_MISMATCH; 404 for LISTING_NOT_FOUND and CART_ITEM_NOT_FOUND; 409 for the rest; any other message becomes CART_UNAVAILABLE (503) (add), or the code or CART_UNAVAILABLE (update, delete). INSUFFICIENT_STOCK adds `details` and CART_ITEM_CHANGED adds `current` parsed from the database detail. CONFIRMED `nextjs/src/app/api/cart/route.js:15-33`, `nextjs/src/app/api/cart/[id]/route.js:12-26`.

## Checkout family
Searched codes: INVALID_QUANTITY, CART_SNAPSHOT_INVALID, OWN_LISTING, LISTING_NOT_FOUND, LISTING_UNAVAILABLE, CLAIM_SALE_ENDED, INSUFFICIENT_STOCK, CART_ITEM_CHANGED, CART_STALE, IDEMPOTENCY_KEY_REUSED, PRICE_UNAVAILABLE, PICKUP_UNAVAILABLE, SELLER_INELIGIBLE, LISTING_CARD_OWNER_MISMATCH, RESERVATION_DRIFT, CHECKOUT_IN_PROGRESS. Status 503 for PRICE_UNAVAILABLE, 400 for INVALID_QUANTITY and CART_SNAPSHOT_INVALID, otherwise 409; no match gives CHECKOUT_CONFLICT (409). CONFIRMED `nextjs/src/app/api/checkout/route.js:48-66`.

## Order family
Transition: ORDER_NOT_FOUND (404); ORDER_NOT_AUTHORIZED, ORDER_TRANSITION_NOT_ALLOWED, INVALID_CANCELLATION_REASON, RESERVATION_DRIFT and the fallback ORDER_TRANSITION_FAILED (all 409) (`nextjs/src/app/api/orders/[id]/transition/route.js:35-40`). Cancellation request and no-show map their own codes but the database functions raise plain-text messages, so only the generic 500 codes (ORDER_CANCELLATION_REQUEST_FAILED, ORDER_NO_SHOW_FAILED) are reachable (CONFIRMED by comparing the routes with `supabase/migrations/20260716000000_phase39_orders.sql:466-529`).

## Auction family
The code is the first word of the database message (split on space or colon). Status by code: NOT_OWNER, CARD_NOT_OWNED, NOT_WINNER, SELLER_CANNOT_BID, SELLER_CANNOT_BUY, NOT_A_MERCHANT, MERCHANT_INCOMPLETE and MERCHANT_PROFILE_REQUIRED are 403; AUCTION_NOT_FOUND is 404; validation codes are 400; PHOTO_REQUIRED and lot-size codes are 422 (409 on the draft edit route); AUCTION_ENDED and CLAIM_WINDOW_EXPIRED are 410; bid rule conflicts are 409; everything else defaults to 409 on most routes and 500 on create and publish. CONFIRMED in each handler's `statusOf` function (see [[Tech-Module-Auctions]]).

## Merchant gate (shared by Singles, Claim Sales and Auctions)
Incomplete seller details: code MERCHANT_PROFILE_REQUIRED, status 422; missing merchant columns: MERCHANT_PROFILE_UNAVAILABLE, status 503 (`nextjs/src/lib/merchantProfile.js:36-44`).

## Full list by code
| Code or message | Statuses | Routes |
|---|---|---|
| (empty list body) | 503 | `GET /api/auctions` |
| A condition photo is required | 422 | `POST /api/facebook-export/[libraryCardId]` |
| A real-life card photo is required before listing. Please photograph your card first. | 422 | `POST /api/listings` |
| A valid idempotency_key UUID is required | 400 | `POST /api/auctions/[id]/extend`, `POST /api/checkout` |
| A valid library_card_id is required / QUANTITY_INVALID / No fields to update | 400 | `PATCH /api/auctions/[id]` |
| A valid pickup_location_id UUID is required | 400 | `POST /api/checkout` |
| ACTION_INVALID | 400 | `PATCH /api/auctions/[id]` |
| AMOUNT_INVALID | 400 | `POST /api/auctions/[id]/bid` |
| AUCTION_ALREADY_PUBLISHED | 409 | `DELETE /api/auctions/[id]` |
| AUCTION_ENDED | 410 | `POST /api/auctions/[id]/bid`, `POST /api/auctions/[id]/buyout`, `POST /api/auctions/[id]/extend` |
| AUCTION_ENDED / CLAIM_WINDOW_EXPIRED | 410 | `POST /api/auctions/[id]/claim` |
| AUCTION_NOT_DRAFT / ALREADY_PUBLISHED / DUPLICATE_LOT_ITEM / RESERVATION_CONFLICT / LOT_UNAVAILABLE / CARD_UNAVAILABLE / | 409 | `POST /api/auctions/[id]/publish` |
| AUCTION_NOT_FOUND | 404 | `PATCH /api/auctions/[id]`, `POST /api/auctions/[id]/claim`, `POST /api/auctions/[id]/publish`, `POST /api/auctions/[id]/relist` |
| AUTH_REQUIRED | 401 | `DELETE /api/cart/[id]`, `GET /api/cart`, `PATCH /api/cart/[id]`, `POST /api/cart` |
| All cards in a claim sale must have condition photos | 422 | `POST /api/claim-sales` |
| Auction not found | 404 | `DELETE /api/auctions/[id]`, `GET /api/auctions/[id]`, `POST /api/auctions/[id]/buyout`, `POST /api/auctions/[id]/extend` and 1 more |
| Auction not found / AUCTION_NOT_FOUND | 404 | `POST /api/auctions/[id]/bid` |
| Auctions are not available yet | 503 | `POST /api/follows` |
| Auctions not yet available | 503 | `DELETE /api/auctions/[id]`, `GET /api/auctions/[id]`, `POST /api/auctions/[id]/bid`, `POST /api/auctions/[id]/extend` |
| BID_TOO_LOW (adds min_next_bid_myr) / USE_BUYOUT / BID_CEILING / BID_TOO_HIGH | 409 | `POST /api/auctions/[id]/bid` |
| Binder name is required | 400 | `POST /api/import/manabox` |
| Binder not found | 404 | `PATCH /api/library/bulk`, `POST /api/library/add` |
| CARD_UNAVAILABLE | 409 | `POST /api/auctions` |
| CART_ITEM_CHANGED | 409 | `PATCH /api/cart/[id]` |
| CART_ITEM_NOT_FOUND | 404 | `PATCH /api/cart/[id]` |
| CART_SNAPSHOT_INVALID | 400 | `POST /api/checkout` |
| CART_UNAVAILABLE | 503 | `DELETE /api/cart/[id]`, `PATCH /api/cart/[id]`, `POST /api/cart` |
| CHECKOUT_RESULT_UNAVAILABLE | 500 | `POST /api/checkout` |
| CLAIM_SALE_CANCEL_FAILED | 500 | `POST /api/claim-sales/[id]/cancel` |
| CLAIM_SALE_CREATE_FAILED | 500 | `POST /api/claim-sales` |
| CLAIM_SALE_EDIT_FAILED | 500 | `PATCH /api/claim-sales/[id]/edit` |
| CLAIM_SALE_NOT_ACTIVE | 409 | `POST /api/claim-sales/[id]/cancel` |
| CSV parse error: <message> | 400 | `POST /api/import/manabox` |
| Cancellation reason must be 5 to 500 characters | 400 | `POST /api/orders/[id]/transition` |
| Cannot delete card with active listings. Remove the listing first. | 409 | `DELETE /api/library/[id]` |
| Cannot delete the default binder | 400 | `DELETE /api/binders/[id]` |
| Cannot edit a <status> claim sale | 400 | `PATCH /api/claim-sales/[id]/edit` |
| Cannot follow a <status> auction / Cannot follow an expired auction | 400 | `POST /api/follows` |
| Cannot follow a <status> claim sale / Cannot follow an expired claim sale | 400 | `POST /api/follows` |
| Cannot follow your own auction | 403 | `POST /api/follows` |
| Cannot follow yourself | 400 | `POST /api/follows` |
| Cannot list N copies; you only own M of this card | 400 | `PATCH /api/listings/[id]`, `POST /api/claim-sales`, `POST /api/listings` |
| Cannot merge a binder into itself | 400 | `POST /api/binders/merge` |
| Cannot reduce quantity ... Unlist or reduce the listing first. | 409 | `PATCH /api/library/[id]` |
| Card not found | 404 | `GET /api/scryfall` |
| Card not found in catalog | 404 | `POST /api/library/add` |
| Card not found in your library | 403 | `POST /api/photos`, `POST /api/photos/confirm` |
| CardKingdom price unavailable for this finish | 422 | `POST /api/facebook-export/[libraryCardId]` |
| Cart is empty | 400 | `POST /api/checkout` |
| Checkout conflicts must be resolved before ordering | 409 | `POST /api/checkout` |
| Checkout is limited to 100 cart items | 400 | `POST /api/checkout` |
| Checkout is not configured yet | 503 | `GET /api/checkout` |
| Checkout returned no orders | 500 | `POST /api/checkout` |
| Claim sale not found | 404 | `GET /api/claim-sales/[id]`, `PATCH /api/claim-sales/[id]/edit`, `POST /api/claim-sales/[id]/cancel`, `POST /api/follows` |
| Claim sales not yet available | 503 | `GET /api/claim-sales/[id]`, `PATCH /api/claim-sales/[id]/edit`, `POST /api/claim-sales/[id]/cancel` |
| Claim sales table not yet migrated. Please run migration-013. | 503 | `POST /api/claim-sales` |
| Could not confirm photo upload | 500 | `POST /api/photos/confirm` |
| Could not create QR upload URL | 500 | `POST /api/profile/merchant` |
| Could not create upload URL | 500 | `POST /api/photos` |
| Could not delete card photo | 500 | `DELETE /api/photos/[libraryCardId]` |
| Could not generate photo URL | 500 | `GET /api/photos/[libraryCardId]` |
| Could not load auction | 500 | `DELETE /api/auctions/[id]`, `POST /api/auctions/[id]/bid`, `POST /api/auctions/[id]/buyout`, `POST /api/auctions/[id]/extend` |
| Could not load card | 500 | `GET /api/facebook-export/[libraryCardId]` |
| Could not load cart | 503 | `GET /api/cart` |
| Could not load export snapshot | 500 | `GET /api/facebook-export/[libraryCardId]` |
| Could not load orders | 500 | `GET /api/orders` |
| Could not prepare condition photo | 500 | `POST /api/facebook-export/[libraryCardId]` |
| Could not remember generated image | 500 | `POST /api/facebook-export/[libraryCardId]` |
| Could not revalidate cart | 503 | `POST /api/checkout` |
| Could not validate auction items / Could not load created auction | 500 | `POST /api/auctions` |
| Could not verify seller payment information | 500 | `GET /api/profile/merchant` |
| Could not verify seller payment profiles | 503 | `POST /api/checkout` |
| Could not verify upload | 500 | `POST /api/photos/confirm` |
| Current prices are temporarily unavailable. Checkout was not created. | 503 | `POST /api/checkout` |
| DUPLICATE_LOT_ITEM | 409 | `POST /api/auctions` |
| DURATION_INVALID / INVALID_DURATION | 400 | `POST /api/auctions/[id]/relist` |
| EXPIRY_SWEEP_UNAVAILABLE | 503 | `GET /api/maintenance/phase45c-expiry` |
| EXPORT_PREPARATION_STALE | 409 | `POST /api/facebook-export/[libraryCardId]` |
| EXTENSION_ALREADY_USED | 409 | `POST /api/auctions/[id]/extend` |
| EXTENSION_INVALID | 400 | `POST /api/auctions/[id]/extend` |
| FOLLOW_CREATE_FAILED | 500 | `POST /api/follows` |
| FOLLOW_DELETE_FAILED | 500 | `DELETE /api/follows` |
| Failed to create binder: <message> | 500 | `POST /api/import/manabox` |
| Failed to delete source binder: <message> | 500 | `POST /api/binders/merge` |
| Failed to fetch cards: <message> | 500 | `POST /api/binders/merge` |
| Failed to fetch from Scryfall | 500 | `GET /api/scryfall` |
| Failed to load IDs | 500 | `GET /api/library` |
| Failed to load auction | 500 | `GET /api/auctions/[id]` |
| Failed to load claim sale | 500 | `GET /api/claim-sales/[id]` |
| Failed to load library | 500 | `GET /api/library` |
| Failed to load sets | 500 | `GET /api/library/sets` |
| Failed to move cards: <message> | 500 | `POST /api/binders/merge` |
| Failed to validate claim sale / Failed to validate auction | 500 | `POST /api/follows` |
| Failed to verify card ownership | 500 | `POST /api/claim-sales` |
| Failed to verify ownership | 500 | `POST /api/listings` |
| Featured listing not found in this claim sale | 400 | `PATCH /api/claim-sales/[id]/edit` |
| File too large (max 5 MB) | 413 | `POST /api/import/manabox` |
| Follow target must be a valid UUID | 400 | `POST /api/follows` |
| Follows table not yet migrated. Please run migration-013. | 503 | `POST /api/follows` |
| Forbidden | 403 | `DELETE /api/photos/[libraryCardId]`, `GET /api/facebook-export/[libraryCardId]`, `GET /api/photos/[libraryCardId]`, `POST /api/facebook-export/[libraryCardId]` |
| IDEMPOTENCY_KEY_REUSED | 409 | `POST /api/checkout` |
| IDEMPOTENCY_KEY_REUSED / CHECKOUT_CONFLICT / PICKUP_UNAVAILABLE / NOT_A_MERCHANT / ALLOCATION_TOO_SMALL / RESERVATION_TR | 409 | `POST /api/auctions/[id]/claim` |
| IDEMPOTENCY_KEY_REUSED / CHECKOUT_CONFLICT / PICKUP_UNAVAILABLE / NOT_A_MERCHANT / ALLOCATION_TOO_SMALL / any other code | 409 | `POST /api/auctions/[id]/buyout` |
| INVALID_CANCELLATION_REASON | 400 | `POST /api/orders/[id]/cancellation-request` |
| INVALID_EXTENSION | 400 | `POST /api/auctions/[id]/extend` |
| INVALID_NO_SHOW_REASON | 400 | `POST /api/orders/[id]/no-show` |
| INVALID_QUANTITY | 400 | `PATCH /api/cart/[id]`, `POST /api/cart` |
| INVALID_QUANTITY / CART_SNAPSHOT_INVALID | 400 | `POST /api/checkout` |
| Imports must go into a new binder | 400 | `POST /api/import/manabox` |
| Internal server error | 500 | `POST /api/pricing/batch` |
| Invalid JSON | 400 | `PATCH /api/auctions/[id]`, `PATCH /api/cart/[id]`, `PATCH /api/claim-sales/[id]/edit`, `PATCH /api/listings/[id]` and 20 more |
| Invalid QR kind | 400 | `DELETE /api/profile/merchant`, `POST /api/profile/merchant` |
| Invalid action | 400 | `PATCH /api/library/bulk` |
| Invalid auction id | 400 | `DELETE /api/auctions/[id]`, `GET /api/auctions/[id]`, `PATCH /api/auctions/[id]`, `POST /api/auctions/[id]/bid` and 5 more |
| Invalid bank_qr storage path / Invalid tng_qr storage path | 400 | `PATCH /api/profile/merchant` |
| Invalid form data | 400 | `POST /api/import/manabox` |
| Invalid library card ID | 400 | `GET /api/facebook-export/[libraryCardId]`, `POST /api/facebook-export/[libraryCardId]` |
| Invalid or tampered generation preparation | 400 | `POST /api/facebook-export/[libraryCardId]` |
| Invalid snapshot commit fields | 400 | `POST /api/facebook-export/[libraryCardId]` |
| Invalid theme_preference | 400 | `PATCH /api/profile` |
| Invalid transition action | 400 | `POST /api/orders/[id]/transition` |
| LISTING_CONFLICT / LISTING_OWNERSHIP_CONFLICT / STOCK_STATE_CONFLICT / LISTING_UNAVAILABLE / LISTING_RESERVED_BY_ORDER | 409 | `POST /api/listings` |
| LISTING_CREATE_FAILED | 500 | `POST /api/listings` |
| LISTING_DELETE_FAILED | 500 | `DELETE /api/listings/[id]` |
| LISTING_LOOKUP_UNAVAILABLE | 503 | `GET /api/listings` |
| LISTING_NOT_FOUND | 404 | `PATCH /api/cart/[id]`, `POST /api/cart` |
| LISTING_OWNERSHIP_CONFLICT | 409 | `POST /api/claim-sales/[id]/cancel` |
| LISTING_RESERVED_BY_ORDER / STOCK_STATE_CONFLICT / LISTING_CONFLICT | 409 | `DELETE /api/listings/[id]`, `PATCH /api/listings/[id]` |
| LISTING_UNAVAILABLE / CLAIM_SALE_ENDED / INSUFFICIENT_STOCK / CART_ITEM_CHANGED | 409 | `POST /api/cart` |
| LISTING_UNAVAILABLE / CLAIM_SALE_ENDED / INSUFFICIENT_STOCK / LISTING_CARD_OWNER_MISMATCH | 409 | `PATCH /api/cart/[id]` |
| LISTING_UPDATE_FAILED | 500 | `PATCH /api/listings/[id]` |
| LOT_ITEM_COUNT_INVALID / LIBRARY_CARD_ID_INVALID / DUPLICATE_LOT_ITEM / INVALID_QUANTITY | 400 | `POST /api/auctions` |
| LOT_TOO_MANY_COPIES | 422 | `POST /api/auctions` |
| LOT_UNAVAILABLE (adds unavailable_items) / AUCTION_NOT_RELISTABLE / any other code | 409 | `POST /api/auctions/[id]/relist` |
| Library card not found | 404 | `GET /api/facebook-export/[libraryCardId]`, `POST /api/facebook-export/[libraryCardId]` |
| Listing ID required | 400 | `GET /api/listings/[id]/condition-proof`, `GET /api/listings/[id]/seller` |
| Listing not found | 404 | `PATCH /api/listings/[id]` |
| Listing not found or no longer active | 404 | `GET /api/listings/[id]/condition-proof`, `GET /api/listings/[id]/seller` |
| MAINTENANCE_UNAUTHORIZED | 401 | `GET /api/maintenance/phase45c-expiry` |
| MERCHANT_PROFILE_INCOMPLETE | 422 | `PATCH /api/profile/merchant` |
| MERCHANT_PROFILE_REQUIRED | 422 | `PATCH /api/claim-sales/[id]/edit`, `PATCH /api/listings/[id]`, `POST /api/claim-sales`, `POST /api/listings` |
| MERCHANT_PROFILE_REQUIRED / MERCHANT_PROFILE_UNAVAILABLE | 422 | `POST /api/auctions`, `POST /api/auctions/[id]/publish`, `POST /api/auctions/[id]/relist` |
| MERCHANT_PROFILE_UNAVAILABLE | 503 | `GET /api/profile/merchant`, `PATCH /api/listings/[id]`, `POST /api/listings` |
| Maximum 5000 items per request | 400 | `POST /api/pricing/batch` |
| Merchant QR storage is not configured yet | 503 | `POST /api/profile/merchant` |
| Missing Supabase env vars | 500 | `GET /api/health` |
| Missing set or collector_number parameter | 400 | `GET /api/scryfall` |
| Must provide claim_sale_id, auction_id, or followee_id | 400 | `DELETE /api/follows`, `POST /api/follows` |
| NOT_A_MERCHANT / MERCHANT_INCOMPLETE | 403 | `POST /api/auctions` |
| NOT_DRAFT | 409 | `DELETE /api/auctions/[id]` |
| NOT_OWNER | 403 | `DELETE /api/auctions/[id]`, `POST /api/auctions/[id]/extend` |
| NOT_OWNER / CARD_NOT_OWNED | 403 | `PATCH /api/auctions/[id]` |
| NOT_OWNER / NOT_A_MERCHANT / MERCHANT_INCOMPLETE | 403 | `POST /api/auctions/[id]/relist` |
| NOT_OWNER / NOT_A_MERCHANT / MERCHANT_INCOMPLETE / MERCHANT_PROFILE_REQUIRED | 403 | `POST /api/auctions/[id]/publish` |
| NOT_WINNER | 403 | `POST /api/auctions/[id]/claim` |
| NO_BUYOUT_PRICE / BUYOUT_UNAVAILABLE | 422 | `POST /api/auctions/[id]/buyout` |
| NO_LOT_ITEMS / EMPTY_LOT / LOT_TOO_MANY_ITEMS / LOT_TOO_MANY_COPIES / PHOTO_REQUIRED | 422 | `POST /api/auctions/[id]/publish` |
| Name must be 1-60 characters | 400 | `PATCH /api/binders/[id]`, `POST /api/binders` |
| No fields to update | 400 | `PATCH /api/listings/[id]` |
| No file uploaded | 400 | `POST /api/import/manabox` |
| No image found | 404 | `GET /api/scryfall` |
| No photo found | 404 | `GET /api/photos/[libraryCardId]` |
| No updatable fields provided | 400 | `PATCH /api/claim-sales/[id]/edit` |
| No valid fields to update | 400 | `PATCH /api/library/[id]` |
| Not found | 404 | `DELETE /api/binders/[id]`, `DELETE /api/library/[id]`, `PATCH /api/library/[id]` |
| ORDER_ALREADY_FINAL | 409 | `POST /api/orders/[id]/cancellation-request` |
| ORDER_CANCELLATION_NOT_AUTHORIZED | 403 | `POST /api/orders/[id]/cancellation-request` |
| ORDER_CANCELLATION_REQUEST_FAILED | 500 | `POST /api/orders/[id]/cancellation-request` |
| ORDER_NOT_AUTHORIZED / ORDER_TRANSITION_NOT_ALLOWED / INVALID_CANCELLATION_REASON / RESERVATION_DRIFT / ORDER_TRANSITION | 409 | `POST /api/orders/[id]/transition` |
| ORDER_NOT_FOUND | 404 | `POST /api/orders/[id]/cancellation-request`, `POST /api/orders/[id]/no-show`, `POST /api/orders/[id]/transition` |
| ORDER_NO_SHOW_ALREADY_REPORTED | 409 | `POST /api/orders/[id]/no-show` |
| ORDER_NO_SHOW_FAILED | 500 | `POST /api/orders/[id]/no-show` |
| ORDER_NO_SHOW_NOT_ELIGIBLE | 409 | `POST /api/orders/[id]/no-show` |
| OWN_LISTING / LISTING_CARD_OWNER_MISMATCH | 403 | `POST /api/cart` |
| OWN_LISTING / LISTING_NOT_FOUND / LISTING_UNAVAILABLE / CLAIM_SALE_ENDED / INSUFFICIENT_STOCK / CART_ITEM_CHANGED / CART | 409 | `POST /api/checkout` |
| One or more cards are already actively listed | 409 | `POST /api/claim-sales` |
| One or more cards are already actively listed (race condition detected) | 409 | `POST /api/claim-sales` |
| One or more cards not found in your library | 403 | `POST /api/claim-sales`, `POST /api/listings` |
| One or more sellers cannot accept payment yet | 409 | `POST /api/checkout` |
| Only the owner can cancel this claim sale | 403 | `POST /api/claim-sales/[id]/cancel` |
| Only the owner can edit this claim sale | 403 | `PATCH /api/claim-sales/[id]/edit` |
| Orders were created, but payment details could not be displayed. | 500 | `POST /api/auctions/[id]/buyout`, `POST /api/auctions/[id]/claim` |
| Oversell check failed - database error. Please try again. | 503 | `PATCH /api/library/[id]` |
| PHOTO_REQUIRED | 422 | `PATCH /api/auctions/[id]`, `POST /api/auctions` |
| PRICE_UNAVAILABLE | 503 | `POST /api/checkout` |
| Photo storage not configured yet. Ask support to apply migration-010. | 503 | `POST /api/photos` |
| Photo too large (<n>KB). Maximum 500KB. | 413 | `POST /api/photos/confirm` |
| Pickup location is unavailable | 409 | `POST /api/checkout` |
| Price data unavailable | 503 | `GET /api/pricing`, `GET /api/profile/value`, `POST /api/facebook-export/[libraryCardId]`, `POST /api/pricing/batch` |
| RESERVATION_TRANSFER_FAILED / unexpected result | 500 | `POST /api/auctions/[id]/buyout` |
| RPC_ERROR or the first word of the function message | 500 | `POST /api/auctions` |
| Rate limited by Scryfall | 429 | `GET /api/scryfall` |
| Reason must be 5 to 500 characters | 400 | `POST /api/orders/[id]/cancellation-request`, `POST /api/orders/[id]/no-show` |
| SELLER_CANNOT_BID | 403 | `POST /api/auctions/[id]/bid` |
| SELLER_CANNOT_BUY | 403 | `POST /api/auctions/[id]/buyout` |
| STARTING_BID_INVALID / BID_INCREMENT_INVALID / DURATION_INVALID / BUYOUT_INVALID / SOFT_CLOSE_INVALID | 400 | `PATCH /api/auctions/[id]`, `POST /api/auctions` |
| Seller payment fields must be strings | 400 | `PATCH /api/profile/merchant` |
| Seller payment information is not configured yet | 503 | `PATCH /api/profile/merchant` |
| Source binder not found | 404 | `POST /api/binders/merge` |
| Storage path mismatch | 403 | `POST /api/photos/confirm` |
| Supabase returned <status> | upstream status | `GET /api/health` |
| TITLE_NOT_ALLOWED | 422 | `PATCH /api/auctions/[id]`, `POST /api/auctions` |
| TITLE_TOO_SHORT ... INVALID_QUANTITY | 400 | `POST /api/auctions/[id]/publish` |
| TITLE_TOO_SHORT / TITLE_TOO_LONG / INVALID_INCREMENT / INVALID_DURATION / STARTING_BID_TOO_LOW / STARTING_BID_TOO_HIGH / | 400 | `PATCH /api/auctions/[id]` |
| Target binder not found | 404 | `POST /api/binders/merge` |
| Title is required | 400 | `POST /api/claim-sales` |
| UNAUTHORIZED | 401 | `GET /api/listings` |
| Unauthorized | 401 | `DELETE /api/auctions/[id]`, `DELETE /api/binders/[id]`, `DELETE /api/follows`, `DELETE /api/library/[id]` and 50 more |
| Upload not found - please try again | 404 | `POST /api/photos/confirm` |
| Valid idempotency_key and pickup_location_id UUIDs are required | 400 | `POST /api/auctions/[id]/buyout`, `POST /api/auctions/[id]/claim` |
| action must be prepare or commit | 400 | `POST /api/facebook-export/[libraryCardId]` |
| any other code | 409, 500 | `POST /api/auctions/[id]/extend`, `POST /api/auctions/[id]/publish` |
| any other function code | 400 | `POST /api/auctions/[id]/bid` |
| any other function code (AUCTION_NOT_DRAFT, DUPLICATE_LOT_ITEM, LOT_TOO_MANY_ITEMS, LOT_TOO_MANY_COPIES, LOT_ITEM_NOT_FO | 409 | `PATCH /api/auctions/[id]` |
| binder_id is required | 400 | `POST /api/library/add` |
| binder_id required for move | 400 | `PATCH /api/library/bulk` |
| card_ids must be a non-empty array | 400 | `POST /api/claim-sales` |
| card_ids must contain valid UUIDs and at most 10,000 unique cards | 400 | `POST /api/claim-sales` |
| condition must be one of M, NM, LP, MP, HP, DMG | 400 | `POST /api/library/add` |
| database message | 500 | `DELETE /api/binders/[id]`, `DELETE /api/library/[id]`, `DELETE /api/profile/merchant`, `GET /api/binders` and 9 more |
| database message plus processed count | 500 | `DELETE /api/library/bulk` |
| database message plus processed count (star/unstar) | 500 | `PATCH /api/library/bulk` |
| delivery_option must be pickup | 400 | `POST /api/claim-sales` |
| display_name must be a string | 400 | `PATCH /api/profile` |
| duration_hours must be 1, 3, 6, 12, or 24 | 400 | `PATCH /api/listings/[id]` |
| duration_hours must be an integer between 1 and 24 | 400 | `POST /api/claim-sales` |
| duration_hours required and must be 1, 3, 6, 12, or 24 | 400 | `POST /api/listings` |
| error.message | 500 | `GET /api/health` |
| foil must be one of normal, foil, etched | 400 | `POST /api/library/add` |
| ids must contain valid UUIDs | 400 | `DELETE /api/library/bulk`, `PATCH /api/library/bulk` |
| ids required | 400 | `DELETE /api/library/bulk`, `PATCH /api/library/bulk` |
| items must be an array | 400 | `POST /api/pricing/batch` |
| library_card_id and storage_path are required | 400 | `POST /api/photos/confirm` |
| library_card_id is required | 400 | `POST /api/photos` |
| library_card_id required | 400 | `POST /api/listings` |
| library_card_id values must be valid UUIDs and contain at most 10,000 unique cards | 400 | `POST /api/listings` |
| multiplier must be 2.5, 2.8 or 3.0 | 400 | `PATCH /api/listings/[id]`, `POST /api/facebook-export/[libraryCardId]`, `POST /api/listings` |
| no error status | 200 | `GET /api/cart/count`, `GET /api/claim-sales`, `GET /api/listings/card/[scryfallId]`, `GET /api/listings/facets` |
| quantities must be positive integers | 400 | `POST /api/claim-sales` |
| quantity must be a positive integer | 400 | `PATCH /api/listings/[id]`, `POST /api/listings` |
| redirect to /login | 307 | `POST /api/import/manabox` |
| redirect:auth_callback_failed | 302 | `GET /auth/callback` |
| scryfall_id is required | 400 | `POST /api/library/add` |
| source_id and target_id are required | 400 | `POST /api/binders/merge` |
| unhandled | 500 | `POST /api/auth/signout` |
| warning + code | 409/503/500 | `POST /api/claim-sales` |
## Known gaps
- Older routes still return database messages for constraint or database failures: catalog search, manual add, library edit, binders, profile, claim sale creation insert path (fallback only), import (binder creation).
- Because some mappings are never reachable, the same business refusal can show as a generic failure in the screen.
- Status choices are not uniform (for example LOT_TOO_MANY_COPIES is 422 or 409 depending on the route).

## Sources
- `nextjs/src/lib/stockErrors.js:3-19`
- `nextjs/src/app/api/cart/route.js:15-33`
- `nextjs/src/app/api/cart/[id]/route.js:12-26`
- `nextjs/src/app/api/checkout/route.js:48-66`
- `nextjs/src/app/api/orders/[id]/transition/route.js:35-40`
- `nextjs/src/app/api/orders/[id]/cancellation-request/route.js:29-43`
- `nextjs/src/app/api/orders/[id]/no-show/route.js:39-53`
- `nextjs/src/app/api/auctions/route.js:43-68`
- `nextjs/src/lib/merchantProfile.js:36-44`
- `supabase/migrations/20260716000000_phase39_orders.sql:466-529`
