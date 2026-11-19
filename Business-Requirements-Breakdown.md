# Business FSD — Requirements: overview and collection

**Released version (`main` 34cf0b6).** "Built" = code present in the released source, not live acceptance. "Partial" = incomplete or without a reachable screen. "Not released" = in progress elsewhere. Priority and acceptance wording are **INFERRED** proposals; the described behaviours are CONFIRMED in the linked module pages.

The requirement breakdown is split over four pages: [[Business-Requirements-Breakdown]] (this page: Accounts, Catalog, Library, Add and scanner), [[Business-Requirements-Selling]], [[Business-Requirements-Buying]] and [[Business-Requirements-Support]].

## Accounts and seller eligibility
Plain-language view [[Module-Accounts]]; technical [[Tech-Module-Accounts]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-accounts-01 | A person can access and maintain only their own account. | High | Built | The owner can sign in and update display name and theme; no one else can edit that profile. |
| BR-accounts-02 | Sellers complete payment details before offering cards. | High | Built | An incomplete seller cannot create offers (single, Claim Sale, auction) but can use the collection and remove offers. |
| BR-accounts-03 | Deactivating an account stops its use. | Medium | Partial | Deactivation signs the person out and blocks the main screens; offers stay live and non-screen requests are not blocked (gap). |

## Catalog and search
[[Module-Catalog]]; technical [[Tech-Module-Catalog]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-catalog-01 | Find the exact printing, not only the card name. | High | Built | Results show editions with set and collector number; an empty search shows nothing; no match shows an honest empty state. |
| BR-catalog-02 | Keep the catalog usable. | Medium | Partial | The code reads a catalog list; how it is refreshed is not defined in the release (operator scripts only). |

## Collection, binders and selection
[[Module-Library]]; technical [[Tech-Module-Library]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-library-01 | Organise copies in owned, named binders. | High | Built | Changes to copies, finish or condition apply to the chosen owned row and never go below offered or reserved copies. |
| BR-library-02 | Select all matching rows, including those not yet loaded. | Medium | Built | Bulk actions use the explicit selection; the default binder cannot be deleted. |
| BR-library-03 | Merging binders never loses cards. | High | Partial | Merge moves the cards then deletes the source binder; very large binders may lose cards beyond the response cap (gap, INFERRED). |

## Manual add and camera scanner
[[Module-Add-Scanner]]; technical [[Tech-Module-Add-Scanner]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-add-scanner-01 | Add a chosen printing to an owned binder. | High | Built | Explicit confirmation adds the chosen copies, finish and condition; a repeated request must not double-count (gap today). |
| BR-add-scanner-02 | Scan cards with the camera, add them to a shelf and confirm in one batch. | Medium | **Not released — in progress** | Business intent only; image-first matching is planned; acceptance is not defined by the released source. |

## Sources
- `nextjs/src/middleware.js:24-63`
- `nextjs/src/lib/merchantProfile.js:3-44`
- `nextjs/src/app/api/catalog/search/route.js:88-190`
- `nextjs/src/app/api/library/route.js:5-57`
- `nextjs/src/app/api/library/[id]/route.js:100-201`
- `nextjs/src/app/api/binders/merge/route.js:12-86`
- `nextjs/src/app/api/library/add/route.js:15-102`
