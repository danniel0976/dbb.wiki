# Technical FSD — Catalog and search

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Catalog]].

## Purpose and user-facing behaviour
Find a card by name and pick the exact printing (set and collector number). Search is available to signed-in users through the add-card dialog. A separate public proxy resolves a card image from a set code and collector number.

## Components and libraries
- `nextjs/src/components/AddCardModal.js` (search box and printing choice), `nextjs/src/components/AdvancedSearchPanel.js` (library filters, not catalog search).
- `nextjs/src/lib/scryfall.js` and `nextjs/src/lib/supabase.js` (client helpers that call the public image proxy and the pricing route).
- Orphan, unused in the released screens: `nextjs/src/components/ClaimSaleImageGenerator.js` (calls catalog search and batch pricing but is imported nowhere).

## API contracts
#### `GET /api/catalog/search`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `q`: string, trimmed, substring match on name (percent and underscore are not escaped)
  - `set`: string, lower-cased exact set code
  - `rarity`: string, lower-cased exact
  - `type`: string, substring on type line
  - `color`: letters from W U B R G C, upper-cased, overlap match
  - `cmc_min`: number, ignored when blank or not numeric
  - `cmc_max`: number, same
  - `foil_only`: "1" or "true"
  - `sort`: name|set|cmc_low|cmc_high|rarity_low|rarity_high (aliases cmc, rarity; unknown falls back to name)
  - `group`: "0" returns rows; anything else groups by card name
  - `page`: integer >= 1, default 1
  - `limit`: integer 1..40, default 20
- `rule`: at least one of q, set, rarity, type, color, cmc_min, cmc_max, foil_only is required

**Response**
- `200_grouped`:
  - `groups`:
    - item:
      - `name`: string
      - `type_line`: string|null
      - `cmc`: number|null
      - `mana_cost`: string|null
      - `colors`: array
      - `editions`:
        - item:
          - `scryfall_id`: string
          - `set_code`: string
          - `set_name`: string|null
          - `collector_number`: string
          - `rarity`: string|null
          - `image_uris`: object|null
          - `finishes`: array (default ["nonfoil"])
  - `total`: integer
  - `page`: integer
  - `limit`: integer
  - `has_more`: boolean
- `200_rows`:
  - `results`: catalog rows
  - `total`: integer
  - `page`: integer
  - `limit`: integer
  - `has_more`: boolean
- `200_no_filter`:
  - `results`: []
  - `groups`: []
  - `total`: 0
  - `page`: integer
  - `limit`: integer

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 500 | database message | query error other than a missing column (the message is returned as-is). |

**Effective permissions:** Signed-in users only; catalog rows are readable by the authenticated role (policy card_index read, to authenticated, using true). Catalog writes are service only.

**Depends on:** card_index (select; fallback to a smaller column list when database code 42703)

**Known gaps:**
- A non-numeric page or limit becomes NaN and is passed to the range; the resulting outcome is INFERRED to be a 500.
- Paging applies to rows before grouping, so one card name can be split across pages.

**Sources:** `nextjs/src/app/api/catalog/search/route.js:88`, `nextjs/src/app/api/catalog/search/route.js:95-117`, `nextjs/src/app/api/catalog/search/route.js:131-157`, `nextjs/src/app/api/catalog/search/route.js:163-190`, `supabase/migrations/20260718000000_phase41_search_sort_hardening.sql:24-26`

#### `GET /api/scryfall`
**Who can call:** public. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `set`: string, required (set code)
  - `cn`: string, required (collector number)

**Response**
- `200`:
  - `image_crop_url`: string, normal-size card image address
  - `image_png_url`: string|undefined, full PNG address
- `cache`: upstream response cached 86400 seconds by the framework fetch cache

| Status | Code or message | When |
|---|---|---|
| 400 | Missing set or collector_number parameter | set or cn absent/empty. |
| 429 | Rate limited by Scryfall | upstream returned 429. |
| 404 | Card not found | upstream non-OK status other than 429. |
| 404 | No image found | upstream OK but no usable image (top-level or first face). |
| 500 | Failed to fetch from Scryfall | network error or JSON parse failure. |

**Effective permissions:** Public, unauthenticated proxy; no database access; no per-caller limit in this handler.

**Depends on:** none (proxies the public Scryfall card API; no table or RPC)

**Known gaps:**
- set and cn are placed into the upstream query without encoding (INFERRED: query-token injection against the upstream search).

**Sources:** `nextjs/src/app/api/scryfall/route.js:3`, `nextjs/src/app/api/scryfall/route.js:16-23`, `nextjs/src/app/api/scryfall/route.js:62-77`

## Data, constraints and dependencies
- `card_index` holds one row per printing (14 columns): printing id (uuid), name, set code and name, collector number, rarity (and a generated `rarity_rank`: common 10, uncommon 20, rare 30, mythic 40, anything else null), colours, type line, mana value, mana cost, image addresses and finishes (`supabase/migrations/20260101000000_dbb_baseline.sql:73-85`, `supabase/migrations/20260718000000_phase41_search_sort_hardening.sql:4-14`).
- Indexes support name search (full text, prefix and trigram), set, colours, rarity and rarity rank.
- The policy "card_index read" lets the authenticated role read every row; there is no write policy, so writes are service only.
- The released chain has no `catalog_state`, `catalog_refresh_staging` or `catalog_current` objects; any "atomic catalog refresh" described in earlier drafts is not part of this version (CONFIRMED by the table list in [[Tech-Data-Dictionary]]).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| No filter at all | 200 with empty groups and rows | CONFIRMED `nextjs/src/app/api/catalog/search/route.js:113-115` |
| No session | 401 | CONFIRMED `nextjs/src/app/api/catalog/search/route.js:91-93` |
| Matches found | Grouped by card name, each group listing editions | CONFIRMED `nextjs/src/app/api/catalog/search/route.js:163-188` |
| Equal sort keys or missing mana value / rarity rank | Stable tie-breakers end in the printing id; missing values last | CONFIRMED `nextjs/src/app/api/catalog/search/route.js:7-52` |
| Older schema (missing column) | Falls back to a smaller column list | CONFIRMED `nextjs/src/app/api/catalog/search/route.js:135-153` |
| Database failure | 500 with the database message | CONFIRMED `nextjs/src/app/api/catalog/search/route.js:154-157` |
| Image proxy upstream limit | 429 passed through | CONFIRMED `nextjs/src/app/api/scryfall/route.js:26-32` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Add a card by search | `LibraryView` opens `AddCardModal` | `GET /api/catalog/search`, then `POST /api/library/add` | `card_index` | `nextjs/scripts/phase30-test-add-card-overhaul.mjs`, `nextjs/scripts/phase41-test-search-sort-filter.mjs`, `nextjs/scripts/regression-suite.mjs` |
| Card image lookup by set and number | `nextjs/src/lib/supabase.js` helper | `GET /api/scryfall` | none (public card API) | `nextjs/scripts/regression-suite.mjs` |
| Printing price lookup | `nextjs/src/lib/supabase.js` helper | `GET /api/pricing` (see [[Tech-Module-Pricing]]) | price cache | `nextjs/scripts/regression-suite.mjs` |
| Sale-image prototype | `ClaimSaleImageGenerator` (no importer) | `GET /api/catalog/search`, `POST /api/pricing/batch` | `card_index` | none |

## Test coverage
Presence only (CONFIRMED): `nextjs/scripts/phase41-test-search-sort-filter.mjs`, `nextjs/scripts/phase30-test-add-card-overhaul.mjs`, `nextjs/scripts/test-filters.mjs`, `nextjs/scripts/regression-suite.mjs`. Whether they pass is UNKNOWN.

## Known gaps
- A non-numeric `page` or `limit` becomes NaN and reaches the range query (INFERRED to produce a 500).
- The substring match does not escape percent and underscore (INFERRED: they act as wildcards).
- Paging is by row before grouping, so a card name can span two pages.
- Database error text is returned to the caller (privacy gap).
- Catalog data freshness and the process that fills `card_index` are outside the released migrations: only the importer script `nextjs/scripts/import-catalog.mjs` is present (UNKNOWN whether and when it runs).

Related: [[Tech-API-Reference]], [[Tech-Data-Model]], [[Business-Requirements-Breakdown]].

## Sources
- `nextjs/src/app/api/catalog/search/route.js:88`
- `nextjs/src/app/api/catalog/search/route.js:95-117`
- `nextjs/src/app/api/catalog/search/route.js:131-157`
- `nextjs/src/app/api/catalog/search/route.js:163-190`
- `supabase/migrations/20260718000000_phase41_search_sort_hardening.sql:24-26`
- `nextjs/src/app/api/scryfall/route.js:3`
- `nextjs/src/app/api/scryfall/route.js:16-23`
- `nextjs/src/app/api/scryfall/route.js:62-77`
- `supabase/migrations/20260101000000_dbb_baseline.sql:73-89`
- `supabase/migrations/20260718000000_phase41_search_sort_hardening.sql:4-26`
- `nextjs/src/components/AddCardModal.js:650`
- `nextjs/src/components/ClaimSaleImageGenerator.js:81-89`
