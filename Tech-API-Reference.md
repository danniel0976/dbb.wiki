# Technical FSD — API reference

**Released version (`main` 34cf0b6).** This page indexes every exported route handler: 22 tables, 226 columns and 44 function signatures across 14 migrations; 73 method-route pairs in 52 route files. The machine-readable receipt is `API-Contract-Verification.json` (same data, one record per method-route pair). Full per-route contracts (input and output fields, nullable cases, bounds, error statuses, effective permissions, database dependencies, sources) are on the module pages listed below. Error codes are collected in [[Tech-API-Error-Catalog]]; permissions in [[Tech-Permissions-Matrix]].

## Conventions that apply to every route
- **Evidence labels:** CONFIRMED (source-inspected), INFERRED (reasoned from source), UNKNOWN (not established). No live request was made.
- **Who can call:** "session" means the server validated the signed-in user from the cookie (`nextjs/src/lib/supabaseServer.js:4-23`); a caller-supplied account id is never trusted. "public" routes have no check. The scheduler route needs a bearer secret. Middleware redirects anonymous browsers only for `/library`, `/binders`, `/profile`, `/import`, `/cart` and `/api/import` (`nextjs/src/middleware.js:27-38`); all other API routes answer for themselves.
- **Privileged client:** many handlers use the service-role client after checking the caller. That client bypasses row-level security, so each such route must itself scope by the caller id; the contracts state how.
- **Error shapes differ by family:** simple routes return `{ error: "text" }`; stock-sensitive routes return `{ error: CODE, code: CODE }`; cart routes put the code in `error` as well; auction routes return `{ error: FIRST_WORD_OF_DATABASE_MESSAGE }`; fail-soft read routes return an empty successful body. Unmapped database messages are returned as text on some older routes (privacy gap noted per route).
- **Idempotency:** only checkout (cart) and the auction buyout, claim and extension use a caller-supplied UUID key; creation routes elsewhere have none.
- **Fallbacks for missing columns:** several handlers retry without newer columns when the database reports an undefined column (code 42703). On the released schema those columns exist, so the fallbacks are dormant.
- **Row caps:** the local API configuration limits responses to 1000 rows (`supabase/config.toml:11`); helpers page below that limit, some routes do not (noted per route).
- **Removed route:** `/api/match-card` is not part of this version; a regression script guards its removal (`nextjs/scripts/phase46-test-match-card-removal.mjs`). There is no batch add route and no auction user interface in this version.

## Module pages holding the full contracts
| Module | Contract page | Routes |
|---|---|---|
| Accounts and seller eligibility | [[Tech-Module-Accounts]] | sign-in callback, sign-out, profile, merchant details, deactivate |
| Catalog and search | [[Tech-Module-Catalog]] | catalog search, public image proxy |
| Collection, binders and selection | [[Tech-Module-Library]] | library, sets, single and bulk edit, binders, merge, manual add |
| Manual add and camera scanner | [[Tech-Module-Add-Scanner]] | manual add only (scanner not released) |
| Collection-file import | [[Tech-Module-Import]] | ManaBox import |
| Singles marketplace | [[Tech-Module-Listings]] | listings, facets, card listings, seller, condition proof |
| Claim Sales | [[Tech-Module-Claim-Sales]] | list, create, detail, edit, cancel |
| Reference prices | [[Tech-Module-Pricing]] | pricing, batch pricing, collection value |
| Cart and checkout | [[Tech-Module-Cart-Checkout]] | cart, count, items, checkout |
| Orders | [[Tech-Module-Orders]] | orders, transition, cancellation request, no-show |
| Condition photos and export | [[Tech-Module-Photos-Export]] | photo upload, confirm, read, delete, sale-image export |
| Following | [[Tech-Module-Follows]] | follows |
| Auctions | [[Tech-Module-Auctions]] | eleven auction method-routes |
| Operations | [[Tech-Module-Operations]] | health, expiry sweep |

## Inventory of all method-route pairs
The index below is generated from the contract data and matches the exported handlers of every `route.js` file (checked by `tools/build_contracts.py`).

| Module | Method and route | Who can call | Success result (short) | Error statuses | Source |
|---|---|---|---|---|---|
| Auctions | `GET /api/auctions` | session | 200: auctions, total, hasMore, page | 401, 503 | `nextjs/src/app/api/auctions/route.js:127` |
| Auctions | `POST /api/auctions` | session + complete seller payment profile | 201: auction | 400, 401, 403, 409, 422, 500 | `nextjs/src/app/api/auctions/route.js:207` |
| Auctions | `GET /api/auctions/[id]` | session | 200: auction fields, seller, seller_name, items, current_bid | 400, 401, 404, 500, 503 | `nextjs/src/app/api/auctions/[id]/route.js:80` |
| Auctions | `PATCH /api/auctions/[id]` | session + owner (draft only) | 200:  | 400, 401, 403, 404, 409, 422 | `nextjs/src/app/api/auctions/[id]/route.js:162` |
| Auctions | `DELETE /api/auctions/[id]` | session + owner (draft only) | 200:  | 400, 401, 403, 404, 409, 500, 503 | `nextjs/src/app/api/auctions/[id]/route.js:195` |
| Auctions | `POST /api/auctions/[id]/bid` | session, not the seller | 200: result_code, current_bid_myr, min_next_bid_myr, expires_at, bid_count | 400, 401, 403, 404, 409, 410, 500, 503 | `nextjs/src/app/api/auctions/[id]/bid/route.js:22` |
| Auctions | `POST /api/auctions/[id]/buyout` | session, not the seller | 201: orders, idempotent_replay, payment_visibility | 400, 401, 403, 404, 409, 410, 422, 500 | `nextjs/src/app/api/auctions/[id]/buyout/route.js:43` |
| Auctions | `POST /api/auctions/[id]/claim` | session, the winner | 201: orders, idempotent_replay, payment_visibility | 400, 401, 403, 404, 409, 410, 500 | `nextjs/src/app/api/auctions/[id]/claim/route.js:30` |
| Auctions | `POST /api/auctions/[id]/extend` | session + owner | 200: result_code, new_expires_at | 400, 401, 403, 404, 409, 410, 500, 503 | `nextjs/src/app/api/auctions/[id]/extend/route.js:13` |
| Auctions | `POST /api/auctions/[id]/publish` | session + owner + complete seller payment profile | 200: auction_id, expires_at | 400, 401, 403, 404, 409, 422, 500 | `nextjs/src/app/api/auctions/[id]/publish/route.js:34` |
| Auctions | `POST /api/auctions/[id]/relist` | session + owner + complete seller payment profile | 201: result_code, new_auction_id, expires_at | 400, 401, 403, 404, 409, 422 | `nextjs/src/app/api/auctions/[id]/relist/route.js:14` |
| Accounts | `POST /api/auth/signout` | public (acts on the caller session if any) | success: HTTP redirect to /login on the request origin after clearing the session | 500 | `nextjs/src/app/api/auth/signout/route.js:5` |
| Library | `GET /api/binders` | session | 200: binders | 401, 500 | `nextjs/src/app/api/binders/route.js:29` |
| Library | `POST /api/binders` | session | 201: binder | 400, 401, 500 | `nextjs/src/app/api/binders/route.js:4` |
| Library | `PATCH /api/binders/[id]` | session + owner | 200: binder | 400, 401, 500 | `nextjs/src/app/api/binders/[id]/route.js:4` |
| Library | `DELETE /api/binders/[id]` | session + owner | 200: success | 400, 401, 404, 500 | `nextjs/src/app/api/binders/[id]/route.js:32` |
| Library | `POST /api/binders/merge` | session + owner | 200: success, moved | 400, 401, 404, 500 | `nextjs/src/app/api/binders/merge/route.js:12` |
| Cart-Checkout | `GET /api/cart` | session | 200: items, total_units | 401, 503 | `nextjs/src/app/api/cart/route.js:41` |
| Cart-Checkout | `POST /api/cart` | session | 201: item, already_in_cart, available_quantity | 400, 401, 403, 404, 409, 503 | `nextjs/src/app/api/cart/route.js:133` |
| Cart-Checkout | `PATCH /api/cart/[id]` | session + owner | 200: item, available_quantity, idempotent_replay | 400, 401, 404, 409, 503 | `nextjs/src/app/api/cart/[id]/route.js:34` |
| Cart-Checkout | `DELETE /api/cart/[id]` | session + owner | 200: success | 401, 503 | `nextjs/src/app/api/cart/[id]/route.js:55` |
| Cart-Checkout | `GET /api/cart/count` | optional session | 200: count | 200 | `nextjs/src/app/api/cart/count/route.js:7` |
| Catalog | `GET /api/catalog/search` | session | 200_grouped: groups, total, page, limit, has_more | 401, 500 | `nextjs/src/app/api/catalog/search/route.js:88` |
| Cart-Checkout | `GET /api/checkout` | session | 200: locations | 401, 503 | `nextjs/src/app/api/checkout/route.js:119` |
| Cart-Checkout | `POST /api/checkout` | session | 201: orders, idempotent_replay, payment_visibility | 400, 401, 409, 500, 503 | `nextjs/src/app/api/checkout/route.js:133` |
| Claim-Sales | `GET /api/claim-sales` | public | 200: claim_sales, total, hasMore, page, note | 200 | `nextjs/src/app/api/claim-sales/route.js:25` |
| Claim-Sales | `POST /api/claim-sales` | session + complete seller payment profile | 201: claim_sale, listings | 400, 401, 403, 409, 409/503/500, 422, 500, 503 | `nextjs/src/app/api/claim-sales/route.js:242` |
| Claim-Sales | `GET /api/claim-sales/[id]` | public; optional session | 200: id, title, description, set_code, user_id | 404, 500, 503 | `nextjs/src/app/api/claim-sales/[id]/route.js:18` |
| Claim-Sales | `POST /api/claim-sales/[id]/cancel` | session + owner | 200: success, claim_sale | 401, 403, 404, 409, 500, 503 | `nextjs/src/app/api/claim-sales/[id]/cancel/route.js:11` |
| Claim-Sales | `PATCH /api/claim-sales/[id]/edit` | session + owner + complete seller payment profile | 200: success | 400, 401, 403, 404, 422, 500, 503 | `nextjs/src/app/api/claim-sales/[id]/edit/route.js:19` |
| Photos-Export | `GET /api/facebook-export/[libraryCardId]` | session + owner | 200: snapshot, none | 400, 401, 403, 404, 500 | `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:228` |
| Photos-Export | `POST /api/facebook-export/[libraryCardId]` | session + owner | 200_prepare: version, user_id, library_card_id, generation_id, scryfall_id | 400, 401, 403, 404, 409, 422, 500, 503 | `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:247` |
| Follows | `GET /api/follows` | session | 200_check: following | 401 | `nextjs/src/app/api/follows/route.js:24` |
| Follows | `POST /api/follows` | session | 201: following, id | 400, 401, 403, 404, 500, 503 | `nextjs/src/app/api/follows/route.js:260` |
| Follows | `DELETE /api/follows` | session | 200: success, note | 400, 401, 500 | `nextjs/src/app/api/follows/route.js:381` |
| Operations | `GET /api/health` | public | 200: status, cards, timestamp | 500, upstream status | `nextjs/src/app/api/health/route.js:9` |
| Import | `POST /api/import/manabox` | session (middleware redirects anonymous callers) | 200: inserted, merged, skipped, binderId, binderName | 307, 400, 401, 413, 500 | `nextjs/src/app/api/import/manabox/route.js:25` |
| Library | `GET /api/library` | session | 200: cards, total, page, hasMore | 401, 500 | `nextjs/src/app/api/library/route.js:5` |
| Library | `PATCH /api/library/[id]` | session + owner | 200: card | 400, 401, 404, 409, 500, 503 | `nextjs/src/app/api/library/[id]/route.js:100` |
| Library | `DELETE /api/library/[id]` | session + owner | 200: success, photo_cleanup_pending | 401, 404, 409, 500 | `nextjs/src/app/api/library/[id]/route.js:156` |
| Library | `POST /api/library/add` | session | 200: ok, inserted, merged, card_name | 400, 401, 404, 500 | `nextjs/src/app/api/library/add/route.js:15` |
| Library | `PATCH /api/library/bulk` | session | 200_star: success | 400, 401, 404, 500 | `nextjs/src/app/api/library/bulk/route.js:13` |
| Library | `DELETE /api/library/bulk` | session | 200: success | 400, 401, 500 | `nextjs/src/app/api/library/bulk/route.js:80` |
| Library | `GET /api/library/sets` | session | 200: sets | 401, 500 | `nextjs/src/app/api/library/sets/route.js:5` |
| Listings | `GET /api/listings` | public browse; session for owner lookup | 200_browse: listings, total, hasMore, page | 401, 503 | `nextjs/src/app/api/listings/route.js:51` |
| Listings | `POST /api/listings` | session + complete seller payment profile | 201: listings | 400, 401, 403, 409, 422, 500, 503 | `nextjs/src/app/api/listings/route.js:311` |
| Listings | `PATCH /api/listings/[id]` | session + owner + complete seller payment profile | 200: listing | 400, 401, 404, 409, 422, 500, 503 | `nextjs/src/app/api/listings/[id]/route.js:54` |
| Listings | `DELETE /api/listings/[id]` | session + owner | 200: success | 401, 409, 500 | `nextjs/src/app/api/listings/[id]/route.js:15` |
| Listings | `GET /api/listings/[id]/condition-proof` | public | 200: photo_url | 400, 404 | `nextjs/src/app/api/listings/[id]/condition-proof/route.js:20` |
| Listings | `GET /api/listings/[id]/seller` | public | 200: seller | 400, 404 | `nextjs/src/app/api/listings/[id]/seller/route.js:20` |
| Listings | `GET /api/listings/card/[scryfallId]` | public | 200: listings | 200 | `nextjs/src/app/api/listings/card/[scryfallId]/route.js:17` |
| Listings | `GET /api/listings/facets` | public | 200: sets, rarities, cardTypes | 200 | `nextjs/src/app/api/listings/facets/route.js:18` |
| Operations | `GET /api/maintenance/phase45c-expiry` | scheduler bearer secret | 200: ok, expired | 401, 503 | `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:10` |
| Orders | `GET /api/orders` | session | 200: orders, configured, thresholds | 401, 500 | `nextjs/src/app/api/orders/route.js:26` |
| Orders | `POST /api/orders/[id]/cancellation-request` | session + buyer of the order | 201: request | 400, 401, 403, 404, 409, 500 | `nextjs/src/app/api/orders/[id]/cancellation-request/route.js:11` |
| Orders | `POST /api/orders/[id]/no-show` | session + buyer or seller of the order | 201: report | 400, 401, 404, 409, 500 | `nextjs/src/app/api/orders/[id]/no-show/route.js:16` |
| Orders | `POST /api/orders/[id]/transition` | session + order participant (role depends on action) | 200: order | 400, 401, 404, 409 | `nextjs/src/app/api/orders/[id]/transition/route.js:13` |
| Photos-Export | `POST /api/photos` | session + owner | 200: upload_url, storage_path, library_card_id | 400, 401, 403, 500, 503 | `nextjs/src/app/api/photos/route.js:22` |
| Photos-Export | `GET /api/photos/[libraryCardId]` | session + owner | 200: url | 401, 403, 404, 500 | `nextjs/src/app/api/photos/[libraryCardId]/route.js:21` |
| Photos-Export | `DELETE /api/photos/[libraryCardId]` | session + owner | 200: success, deleted_storage_path, photo_cleanup_pending | 401, 403, 500 | `nextjs/src/app/api/photos/[libraryCardId]/route.js:64` |
| Photos-Export | `POST /api/photos/confirm` | session + owner | 200: success, url | 400, 401, 403, 404, 413, 500 | `nextjs/src/app/api/photos/confirm/route.js:23` |
| Pricing | `GET /api/pricing` | public | 200_status: status, pricesLoaded, namesLoaded, cacheAgeMin, lastUpdated | 503 | `nextjs/src/app/api/pricing/route.js:18` |
| Pricing | `POST /api/pricing/batch` | public | 200: prices, cache_age_min | 400, 500, 503 | `nextjs/src/app/api/pricing/batch/route.js:14` |
| Accounts | `GET /api/profile` | session | 200: email, created_at, username, display_name, theme_preference | 401 | `nextjs/src/app/api/profile/route.js:7` |
| Accounts | `PATCH /api/profile` | session | 200: success, display_name, theme_preference | 400, 401, 500 | `nextjs/src/app/api/profile/route.js:43` |
| Accounts | `POST /api/profile/deactivate` | session | 200: success | 401, 500 | `nextjs/src/app/api/profile/deactivate/route.js:8` |
| Accounts | `GET /api/profile/merchant` | session | 200: complete, profile | 401, 500, 503 | `nextjs/src/app/api/profile/merchant/route.js:40` |
| Accounts | `POST /api/profile/merchant` | session | 200: upload_url, storage_path, kind | 400, 401, 500, 503 | `nextjs/src/app/api/profile/merchant/route.js:124` |
| Accounts | `PATCH /api/profile/merchant` | session | 200: success, complete | 400, 401, 422, 500, 503 | `nextjs/src/app/api/profile/merchant/route.js:75` |
| Accounts | `DELETE /api/profile/merchant` | session | 200: success | 400, 401, 500 | `nextjs/src/app/api/profile/merchant/route.js:143` |
| Pricing | `GET /api/profile/value` | session | 200: total_usd, total_myr, priced_count, total_count | 401, 500, 503 | `nextjs/src/app/api/profile/value/route.js:8` |
| Catalog | `GET /api/scryfall` | public | 200: image_crop_url, image_png_url | 400, 404, 429, 500 | `nextjs/src/app/api/scryfall/route.js:3` |
| Accounts | `GET /auth/callback` | public (one-time auth code) | success: HTTP redirect to the request origin joined with next, with session cookies set | 302 | `nextjs/src/app/auth/callback/route.js:5` |
## Known gaps
- Routes with no screen caller: `GET /api/claim-sales/[id]`, `GET /api/listings/facets`, `GET /api/profile/value` (only via an unused component), `GET /api/health`, `GET /api/maintenance/phase45c-expiry`, `GET /auth/callback` (reached by the auth provider) and all eleven auction method-routes.
- Routes whose mapped error codes cannot be reached from the database messages: order cancellation request and no-show (see [[Tech-Module-Orders]]).

## Sources
- `nextjs/src/lib/supabaseServer.js:4-23`
- `nextjs/src/middleware.js:27-38`
- `nextjs/src/lib/stockErrors.js:3-19`
- `supabase/config.toml:11`
- `nextjs/scripts/phase46-test-match-card-removal.mjs`
- `API-Contract-Verification.json` (this wiki's receipt, generated by `tools/build_contracts.py`)
