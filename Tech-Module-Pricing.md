# Technical FSD — Reference prices and collection estimates

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Pricing]].

## Purpose and user-facing behaviour
Show a CardKingdom dollar reference for a printing and finish, and turn it into an offered ringgit price: dollar reference × price factor (2.5, 2.8 or 3.0), rounded to the nearest RM 0.50. The same helper prices Bazaar tiles, the cart, checkout and the sale-image export. A collection value estimate sums the owned rows.

## Components and libraries
- `nextjs/src/lib/pricingCache.js` (in-process cache, reload after 24 hours; `sellPrice`, `lookupPrice`, `lookupEntry`).
- `nextjs/src/components/library-detail/priceSummary.js`, `nextjs/src/components/CollectionValue.js` (not imported by any screen, see below).
- Cache builders (operator scripts, not routes): `scripts/build-price-cache.js`, `scripts/README-price-pipeline.md`.

## API contracts
#### `GET /api/pricing`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `scryfallId`: string, optional, exact printing
  - `name`: string, optional fallback by card name
  - `refresh`: "true" forces a reload of the price cache

**Response**
- `200_status`:
  - `status`: "ok"
  - `pricesLoaded`: integer
  - `namesLoaded`: integer
  - `cacheAgeMin`: integer|null
  - `lastUpdated`: ISO string|null
  - `source`: "cardkingdom_via_mtgjson"
- `200_price`:
  - `ckd_usd_price`: number|null
  - `ckd_foil_price`: number|null
  - `ckd_etched_price`: number|null
  - `ckd_buy_price`: number|null
  - `myr_price_2_5/2_8/3_0`: number|null (ringgit, rounded to RM 0.50)
  - `myr_foil_price_*`: number|null
  - `myr_etched_price_*`: number|null
  - `source`: "cardkingdom_via_mtgjson"|"cardkingdom_via_mtgjson_name"|null
  - `lastUpdated`: ISO string|null
- `not_found`: same keys, all null
- `headers`: Cache-Control: public, s-maxage=3600

| Status | Code or message | When |
|---|---|---|
| 503 | Price data unavailable | price cache could not be loaded (body also has details = the error message). |

**Effective permissions:** Public and unauthenticated; no database table; reads a public storage object holding the price cache.

**Depends on:** storage object price-cache/ck-prices.json (public read, cached in process for 24 hours)

**Known gaps:**
- Any caller can force a storage reload with refresh=true (INFERRED abuse vector).
- Error details expose the underlying message.

**Sources:** `nextjs/src/app/api/pricing/route.js:18`, `nextjs/src/app/api/pricing/route.js:37-85`, `nextjs/src/lib/pricingCache.js:42-52`, `nextjs/src/lib/pricingCache.js:54-58`

#### `POST /api/pricing/batch`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `items`: array of {scryfall_id, foil}, at most 5000; foil defaults to "normal"; items without scryfall_id are skipped

**Response**
- `200`:
  - `prices`:
    - `<scryfall_id>:<foil>`:
      - `ckd_usd`: number|null
      - `myr_2_5`: number|null
      - `myr_2_8`: number|null
      - `myr_3_0`: number|null
  - `cache_age_min`: integer|null

| Status | Code or message | When |
|---|---|---|
| 400 | items must be an array | items not an array. |
| 400 | Maximum 5000 items per request | over 5000. |
| 503 | Price data unavailable | cache unavailable (details included). |
| 500 | Internal server error | any other failure, including invalid JSON. |

**Effective permissions:** Public and unauthenticated; no table access.

**Depends on:** storage object price-cache/ck-prices.json (public read)

**Known gaps:**
- Unknown foil strings are priced as normal but keep the raw string in the result key.

**Sources:** `nextjs/src/app/api/pricing/batch/route.js:14`, `nextjs/src/app/api/pricing/batch/route.js:19-24`, `nextjs/src/app/api/pricing/batch/route.js:33-57`

#### `GET /api/profile/value`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `total_usd`: number, 2 decimals
  - `total_myr`: number, 2 decimals (fixed factor 3.0)
  - `priced_count`: integer rows with a price
  - `total_count`: integer library rows (not copies)
- `empty_collection`: all four values 0

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 500 | database message | library read failed. |
| 503 | Price data unavailable | price cache could not be loaded. |

**Effective permissions:** Session user only; own library rows under RLS.

**Depends on:** library_cards (select scryfall_id, foil, quantity; own rows); storage object price cache (public read)

**Known gaps:**
- Library rows are read without paging; collections above the platform row cap are under-valued (INFERRED).
- The ringgit total uses a hard-coded factor of 3.0.

**Sources:** `nextjs/src/app/api/profile/value/route.js:8`, `nextjs/src/app/api/profile/value/route.js:14-54`

## Data, constraints and dependencies
- No database table: prices come from a public storage object `price-cache/ck-prices.json` with two indexes (by printing id and by lower-case card name). Each entry carries normal, foil, etched and buylist dollar values (`nextjs/src/lib/pricingCache.js:1-52`).
- The ringgit rule is applied at read time and again at checkout; the accepted line prices are copied onto order lines (see [[Tech-Module-Cart-Checkout]]).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Printing found for the finish | Dollar price and three ringgit tiers | CONFIRMED `nextjs/src/app/api/pricing/route.js:65-85` |
| Finish missing in the entry | null (never falls back to the normal price) | CONFIRMED `nextjs/src/lib/pricingCache.js:61-68` |
| Printing not found, name supplied | Name-based entry, labelled cardkingdom_via_mtgjson_name | CONFIRMED `nextjs/src/app/api/pricing/route.js:57-61` |
| Nothing found | 200 with every price null | CONFIRMED `nextjs/src/app/api/pricing/route.js:87-104` |
| Cache cannot be loaded | 503 | CONFIRMED `nextjs/src/app/api/pricing/route.js:26-33` |
| Batch with more than 5000 items | 400 | CONFIRMED `nextjs/src/app/api/pricing/batch/route.js:22-24` |
| Collection value, empty library | zeros | CONFIRMED `nextjs/src/app/api/profile/value/route.js:20-22` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Library tile and detail prices | `LibraryView`, `CardDetailModal`, `priceSummary` | `POST /api/pricing/batch` | price cache | `nextjs/scripts/phase42-test-library-price-detail.mjs`, `nextjs/tests/phase42-library-price-rendered-uat.spec.js` |
| Bazaar, home, sale detail prices | `BazaarView`, `HomeView`, `BazaarDetailModal`, `ClaimSaleView` | `POST /api/pricing/batch` | price cache | `nextjs/tests/phase46-backlog-fastfollow-rendered-uat.spec.js` |
| Sale-image price | `FacebookSaleImage` | `POST /api/pricing/batch`, then the export route | price cache | `nextjs/scripts/phase40-runtime-api-test.mjs` |
| Single-price helper | `nextjs/src/lib/supabase.js` | `GET /api/pricing` | price cache | `nextjs/scripts/regression-suite.mjs` |
| Collection value | `CollectionValue` has no importer in the released screens | `GET /api/profile/value` is reachable only through that unused component | `library_cards`, price cache | `nextjs/scripts/perf-baseline.mjs` mentions the route |

## Test coverage
Presence only (CONFIRMED): the scripts and specs above.

## Known gaps
- `GET /api/profile/value` has no live caller; `CollectionValue` is defined but imported nowhere (CONFIRMED by search).
- Any caller can force a cache reload with `refresh=true`; error responses include the underlying message.
- Price-pipeline schedule, freshness and accuracy are UNKNOWN; the 24-hour figure is only the in-memory reload rule.
- The collection value reads the library without paging and uses a fixed factor of 3.0.

Related: [[Tech-Module-Listings]], [[Tech-Module-Photos-Export]], [[Business-Requirements-Selling]].

## Sources
- `nextjs/src/app/api/pricing/route.js:18`
- `nextjs/src/app/api/pricing/route.js:37-85`
- `nextjs/src/lib/pricingCache.js:42-52`
- `nextjs/src/lib/pricingCache.js:54-58`
- `nextjs/src/app/api/pricing/batch/route.js:14`
- `nextjs/src/app/api/pricing/batch/route.js:19-24`
- `nextjs/src/app/api/pricing/batch/route.js:33-57`
- `nextjs/src/app/api/profile/value/route.js:8`
- `nextjs/src/app/api/profile/value/route.js:14-54`
- `nextjs/src/lib/pricingCache.js:1-83`
- `nextjs/src/components/CollectionValue.js:6`
- `scripts/README-price-pipeline.md`
