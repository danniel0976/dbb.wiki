# Technical FSD — Component usage map

**Released version (`main` 34cf0b6).** CONFIRMED by reading import statements and fetch calls (`tools/trace.py`). Import presence is not proof of runtime reachability; absence of an import means no static importer was found.

## Screen → component → API map
| Screen | Components (nested with →) | Libraries | API routes called | Data touched |
|---|---|---|---|---|
| Home (`app/page.js`) | `HomeView` → `ShowcaseRow` → `BazaarCard`; `BazaarDetailModal`; `DBBNav` | `heroListings`, `cartBadge` | `POST /api/cart`, `POST /api/pricing/batch` (+ detail modal calls) | listings, price cache |
| Bazaar (`app/bazaar/page.js`) | `BazaarView` → `BazaarCard`, `BazaarDetailModal`, `ClaimSalesBrowse`, `FilterSheet`, `Sidebar`, `LoadingSkeleton`, `Toast`; `DBBNav` | `listingsQueries`, `bazaarSearchState`, `bazaarShowcase`, `filterSheetState` | `GET /api/listings`, `POST /api/cart`, `POST /api/pricing/batch`, `GET/POST/DELETE /api/follows`, `GET /api/claim-sales` | listings, claim_sales, follows |
| Bazaar detail modal | `BazaarDetailModal` | n/a | `GET /api/listings/card/[scryfallId]`, `GET /api/listings/[id]/seller`, `GET /api/listings/[id]/condition-proof`, `GET/POST/DELETE /api/follows`, `POST /api/pricing/batch` | listings, profiles, card_photos |
| Claim Sales list (`app/claim-sales/page.js`) | `ClaimSaleList`; `DBBNav` | `claimSaleThumbnails` | server reads (page); follow toggles via `ClaimSalesBrowse` in the Bazaar | claim_sales |
| Claim Sale detail | `ClaimSaleView` → `ClaimSaleCard`, `ClaimSaleInspector`; `DBBNav` | `claimSaleAvailability`, `cartBadge` | `POST /api/cart`, `GET /api/listings/[id]/condition-proof`, `PATCH .../edit`, `POST .../cancel`, `GET/POST/DELETE /api/follows`, `POST /api/pricing/batch`, `GET /api/photos/[libraryCardId]` | claim_sales, listings |
| Library (`app/library/page.js`) | `LibraryWithRail` → `BinderRail`, `LibraryView` → `LibraryCard`, `AddCardModal`, `AdvancedSearchPanel`, `BinderPicker`, `CameraCapture`, `CardDetailModal`, `FilterSheet`, `Toast` | `libraryQueries`, `librarySearchState`, `filterSheetState` | `GET /api/library`, `GET /api/library/sets`, `PATCH/DELETE /api/library/[id]`, `PATCH/DELETE /api/library/bulk`, `POST /api/library/add`, `GET /api/catalog/search`, `GET/POST /api/binders`, `PATCH/DELETE /api/binders/[id]`, `POST /api/binders/merge`, `POST /api/claim-sales`, `POST /api/listings`, `POST /api/pricing/batch` | library_cards, binders, card_index |
| Library card detail | `CardDetailModal` → `library-detail/ListingSection` → `ClaimSaleForm`, `priceSummary`; `PhotoSection` → `CameraCapture`; `FacebookSaleImage`; `Toast` | `lib/scryfall` | `GET/POST /api/listings`, `PATCH/DELETE /api/listings/[id]`, `GET/POST/DELETE /api/photos…`, `GET/POST /api/facebook-export/[libraryCardId]`, `POST /api/pricing/batch` | listings, card_photos, fb_export_snapshots |
| Import (`app/import/page.js`) | `ImportWizard`; `DBBNav` | n/a | `POST /api/import/manabox` | binders, library_cards |
| Cart (`app/cart/page.js`) | `CartView`; `DBBNav` | `cartBadge`, `clientUuid` | `GET/POST /api/cart`, `PATCH/DELETE /api/cart/[id]`, `POST /api/checkout`, `GET /api/checkout` | cart_items, orders |
| Orders (`app/orders/page.js`) | `OrdersView` | n/a | `GET /api/orders`, `POST /api/orders/[id]/transition`, `.../cancellation-request`, `.../no-show` | orders and children |
| Profile (`app/profile/page.js`) | `FollowingSection`, `MerchantProfileForm`; `DBBNav` | n/a | `GET/PATCH /api/profile`, `POST /api/profile/deactivate`, `GET/PATCH/POST/DELETE /api/profile/merchant`, `GET/DELETE /api/follows` | profiles, follows |
| Sign in / register / reset | the three `(auth)` pages | `supabaseClient` | none (auth service directly) | auth |
| Navigation bar | `DBBNav` (on most screens) | n/a | `GET /api/cart/count`, `POST /api/auth/signout` | cart_items |
| Binder pages | `app/binders/page.js`, `app/binders/[id]/page.js` redirect to the library | n/a | none | none |

## Shared support
`Toast`, `LoadingSkeleton`, `FilterSheet`, `Sidebar`, `ThemeProvider` and the layout (`app/layout.js` imports `ThemeProvider` and `Toast`) support several screens. Pricing helpers feed library, Bazaar, sale detail, cart and the sale-image maker; persisted order lines keep their own snapshot.

## Components with no static importer (CONFIRMED by search of `nextjs/src`)
- `CollectionValue` (would call `GET /api/profile/value`), `ClaimSaleImageGenerator` (calls catalog search and batch pricing), `CardGrid` and `CardDetail` (older components using `lib/supabase`). None is rendered by a released screen.
- No component refers to any `/api/auctions` route. `GET /api/claim-sales/[id]`, `GET /api/listings/facets`, `GET /api/health`, `GET /api/maintenance/phase45c-expiry` and `GET /auth/callback` have no component caller.

## Reading notes
Dynamic calls, for example the orders screen building its path from the order id and an action name, were resolved by reading the surrounding code (`nextjs/src/app/orders/OrdersView.js:46-80`). The tool's route matching treats any single segment as a path parameter, so a few hits (for example `/api/cart/count` also matching the item route) were corrected by hand.

See [[Tech-Architecture]], [[Tech-API-Reference]] and the Traceability section of each module page via [[Home]].

## Sources
- `nextjs/src/app/layout.js`
- `nextjs/src/app/orders/OrdersView.js:46-80`
- `nextjs/src/components/LibraryView.js:189-500`
- `nextjs/src/components/CardDetailModal.js:271-459`
- `nextjs/src/components/BazaarView.js:170-350`
- `nextjs/src/components/CollectionValue.js:6`
- `nextjs/src/components/ClaimSaleImageGenerator.js:89`
- `nextjs/src/components/DBBNav.js:36`
