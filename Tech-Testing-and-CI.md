# Technical FSD — Testing and CI

**Released version (`main` 34cf0b6).** CONFIRMED = test and workflow files present in source. **No test, build, workflow or live call was executed in this documentation task;** results are UNKNOWN.

## Evidence layers
| Layer | What it can establish | What it cannot establish |
|---|---|---|
| Source-contract and helper scripts | Parsing, state transitions, source invariants, error-mapping contracts | Real grants, contention, deployed reachability |
| Disposable database SQL tests | Migration, function and permission correctness with fixtures | Production schema parity |
| Rendered browser specs | Real UI actions against an isolated backend | Production approval |
| Physical device / card checks | Camera, recognition, device quirks | Not applicable to the released version (scanner unreleased) |

## Workflows in source
- Main workflow (`.github/workflows/ci.yml:3-53`): on pushes and pull requests to `main` and `checkpoint`; installs locked dependencies, **builds first**, then runs every `scripts/phase*-test-*.mjs` file and fails if none are found. Tests with other names (for example `regression-suite.mjs`, `test-*.mjs`) are not part of this loop.
- Rendered workflow (`.github/workflows/rendered-uat.yml:13-80`): starts a disposable backend and runs the browser specs; stops the backend afterwards.
- Schema gates: `supabase/tests/uat_schema_gate.sql:34-63` expects exactly the 14 migration versions of this release; `supabase/tests/rpc_execute_privileges.sql:6-53` lists the 44 function signatures and checks their rights.

## Test inventory by module (presence only)
| Module | Scripts and specs |
|---|---|
| Accounts | `nextjs/scripts/phase39-test-checkout-orders.mjs` (merchant routes) |
| Catalog | `nextjs/scripts/phase41-test-search-sort-filter.mjs`, `nextjs/scripts/test-filters.mjs`, `nextjs/scripts/regression-suite.mjs` |
| Library | `nextjs/scripts/phase29-test-quantity-validation.mjs`, `nextjs/scripts/phase42-test-library-price-detail.mjs`, `nextjs/tests/library-bazaar-passe.spec.js`, `nextjs/tests/library-detail-passc.spec.js` |
| Add / Scanner | `nextjs/scripts/phase30-test-add-card-overhaul.mjs` (manual add only) |
| Import | `nextjs/scripts/test-manabox-parse.js`, `nextjs/scripts/test-import-direct.js` |
| Listings | `nextjs/scripts/phase46-test-listing-lookup-failclosed.mjs`, `nextjs/tests/bazaar-detail-passb.spec.js`, `nextjs/tests/home-bazaar-showcase-move.spec.js`, `supabase/tests/phase45c_protect_reserved_listing.sql` |
| Claim Sales | `nextjs/scripts/phase45c-test-claim-sale-ui.mjs`, `nextjs/tests/phase45c-claim-sale-uat.spec.js` |
| Pricing | `nextjs/scripts/phase42-test-library-price-detail.mjs`, `nextjs/tests/phase42-library-price-rendered-uat.spec.js` |
| Cart and checkout | `nextjs/scripts/phase45c-test-cart-contract.mjs`, `nextjs/scripts/phase45c-test-cart-hardening-repair.mjs`, `nextjs/scripts/phase45c-runtime-cart-uat.mjs`, `supabase/tests/phase45c_cart_hardening.sql` |
| Orders | `nextjs/scripts/phase39-test-checkout-orders.mjs`, `nextjs/scripts/phase45c-test-transition-order-upgrade.mjs` |
| Photos and export | `nextjs/scripts/phase40-test-photo-promotion.mjs`, `nextjs/scripts/phase40-runtime-api-test.mjs`, `nextjs/scripts/phase40-test-rpc-execute.mjs`, `supabase/phase40-integration-test.sql` |
| Follows | `nextjs/scripts/phase45c-test-follows-safe-errors.mjs` |
| Auctions | `supabase/tests/phase45_foundation.sql`, `supabase/tests/phase45_rpcs.sql`, `supabase/tests/phase45_concurrent.sql`, `nextjs/scripts/phase45c-test-auction-concurrency-contract.mjs`, `nextjs/scripts/phase45c-runtime-auction-concurrency.mjs` |
| Operations | `nextjs/scripts/deploy-smoke.sh`, `nextjs/scripts/phase45c-test-cart-hardening-repair.mjs` (expiry route) |

## Routes and functions with no test mention (CONFIRMED by search)
Routes: `/auth/callback`, `/api/auth/signout`, `/api/profile/deactivate`, `/api/library/bulk`, `/api/library/sets`, `/api/binders/merge`, `/api/import/manabox` (parser tests only), `/api/cart/count`, `/api/listings/facets` and every `/api/auctions` route. Functions: all are named in the privilege test; behaviour tests exist for the cart, auction and photo functions; `request_order_cancellation` and `report_order_no_show` are mentioned only by the Phase 39 script and the privilege inventory.

## Coverage notes
Presence of a file naming a route is not coverage of every method on it. Matching was by route path text, so a test that mentions `/api/claim-sales` is credited to the whole family above.

## Scanner acceptance
Not applicable to the released version. Scanner accuracy targets are not claimed here ([[Open-Decisions]]).

## Release control
Implementation, independent review, exact-candidate local UAT, product-owner approval, production action, post-release verification. A green build or this wiki never satisfies that sequence.

## Sources
- `.github/workflows/ci.yml:3-53`
- `.github/workflows/rendered-uat.yml:13-80`
- `supabase/tests/uat_schema_gate.sql:34-63`
- `supabase/tests/rpc_execute_privileges.sql:6-53`
- `nextjs/package.json:5-13`
