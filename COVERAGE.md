# Coverage

**Regeneration of the functional specification against the released version (`main` 34cf0b6).** This page states exactly what is covered, what was checked, and what remains unknown. It is not product acceptance.

## Reconciliation with the released source
22 tables, 226 columns and 44 function signatures across 14 migrations; 73 method-route pairs in 52 route files. The schema counts include columns added inside guarded `DO` blocks; the SQL reader (`tools/sqlscan.py`) is aware of single quotes, double quotes and dollar quotes, so `--` inside a quoted comment string is not read as a comment. The 44 function signatures equal the inventory in `supabase/tests/rpc_execute_privileges.sql:6-53`; the 14 migration versions equal `supabase/tests/uat_schema_gate.sql:34-63`.

Released facts reflected throughout:
- The chain ends with the private-writer hardening migration: all security-definer writers are revoked from public, anonymous and signed-in roles; bulk move is service-only with a destination-owner guard ([[Tech-Permissions-Matrix]]).
- `GET /api/health` reads the legacy `cards` table anonymously ([[Tech-Module-Operations]]).
- There is no batch add route in this version. A `card_index` **table does exist** (baseline migration) and is read by many routes — see the note below.
- The keep-alive schedule (daily 03:00 UTC on the health route) is the only change after `34cf0b6` and is not visible in the pinned source ([[Tech-Operations]]).
- The camera scanner is **in progress and not yet released**: it is described at business level only ([[Module-Add-Scanner]]).

## Module-by-module
| Module | Business page | Technical page | Remaining UNKNOWN or gap |
|---|---|---|---|
| Accounts and seller eligibility | [[Module-Accounts]] | [[Tech-Module-Accounts]] | Hosted auth settings; whether a deactivated user can undo it. |
| Catalog and search | [[Module-Catalog]] | [[Tech-Module-Catalog]] | Where catalog data comes from and how fresh it is. |
| Collection, binders and selection | [[Module-Library]] | [[Tech-Module-Library]] | Hosted row cap for binder merge. |
| Manual add and camera scanner | [[Module-Add-Scanner]] | [[Tech-Module-Add-Scanner]] | Everything about the scanner. |
| Collection-file import | [[Module-Import]] | [[Tech-Module-Import]] | Whole-file recovery semantics. |
| Singles marketplace | [[Module-Listings]] | [[Tech-Module-Listings]] | Live data. |
| Claim Sales | [[Module-Claim-Sales]] | [[Tech-Module-Claim-Sales]] | Exact failing status for out-of-range titles (INFERRED 500). |
| Reference prices | [[Module-Pricing]] | [[Tech-Module-Pricing]] | Price-file refresh cadence. |
| Cart and checkout | [[Module-Cart-Checkout]] | [[Tech-Module-Cart-Checkout]] | Behaviour under heavy contention. |
| Orders | [[Module-Orders]] | [[Tech-Module-Orders]] | Business time promises. |
| Condition photos and export | [[Module-Photos-Export]] | [[Tech-Module-Photos-Export]] | Storage retention. |
| Following | [[Module-Follows]] | [[Tech-Module-Follows]] | Notifications (none found). |
| Auctions | [[Module-Auctions]] | [[Tech-Module-Auctions]] | No user interface exists. |
| Operations | [[Module-Operations]] | [[Tech-Module-Operations]] | Schedules, backups, alerts. |

Contracts written per module (generated from the receipt):

| Module | Method-route pairs with a written contract |
|---|---|
| Accounts | 9 |
| Catalog | 2 |
| Library | 12 |
| Add-Scanner | 0 |
| Import | 1 |
| Listings | 8 |
| Claim-Sales | 5 |
| Pricing | 3 |
| Cart-Checkout | 7 |
| Orders | 4 |
| Photos-Export | 6 |
| Follows | 3 |
| Auctions | 11 |
| Operations | 2 |
| **Total** | **73** |
## Cross-cutting pages
[[Home]], [[Business-Overview]], [[Business-User-Journeys]], [[Business-Requirements-Breakdown]], [[Business-Requirements-Selling]], [[Business-Requirements-Buying]], [[Business-Requirements-Support]], [[Business-Rules-and-Pricing]], [[Business-Glossary]], [[Open-Decisions]], [[Tech-Architecture]], [[Tech-API-Reference]], [[Tech-API-Error-Catalog]], [[Tech-Component-Usage-Map]], [[Tech-Data-Model]], [[Tech-Data-Dictionary]], [[Tech-Permissions-Matrix]], [[Tech-Security-and-Privacy]], [[Tech-Testing-and-CI]], [[Tech-Operations]], [[Tech-System-Logic-Matrix]], [[PROGRESS]].

## Stage-a notes closed in this round
- Nested response and request schemas, helper error mappings and effective permissions are written for every route ([[Tech-API-Error-Catalog]], [[Tech-Permissions-Matrix]], module contracts).
- Remaining honest gaps are listed under "Known gaps" on each module page.

## Discrepancies found and how they were treated
- **`card_index`:** the regeneration brief says the released version has no `card_index`. The source disagrees: the baseline migration creates the `card_index` table and routes read it (`supabase/migrations/20260101000000_dbb_baseline.sql:73-85`, `nextjs/src/app/api/library/add/route.js:67-71`). The wiki follows the source; the brief's statement is read as "no scanner-specific index".
- **Auction interface:** earlier notes said a discovery screen shipped; source search found no caller ([[Tech-Module-Auctions]]).
- **Claim Sale title:** route accepts any non-empty title, database requires 3 to 60 characters ([[Tech-Module-Claim-Sales]]).
- **Earlier draft counts:** the previous round counted 53 route files / 74 pairs for a scanner candidate and 13 baseline migrations. The released version has 52 / 73 and 14 migrations.
- **Authorization notes:** older summaries of universal authentication and full owner CRUD are superseded by the final grants ([[Tech-Permissions-Matrix]]).

## Scanner reconciliation (in progress / not yet released)
- Two scanner review items from the project record were **not provided** to this run (neither their review text nor any fix branches); this wiki therefore does **not** claim they are merged, accepted or fixed. Status: UNKNOWN.
- No scanner source exists at the pinned revision (search of `nextjs/` finds only an unused prototype comment and one test mention); no physical acceptance exists.

## Checks run on these pages
| Gate | Result | Detail |
|---|---|---|
| original_pages_preserved | PASS | 35 of 35 original page names present and non-empty |
| links_zero_broken | PASS | 479 wiki links across 53 pages; 0 broken |
| every_page_has_sources | PASS | 53 of 53 pages have a non-empty Sources section |
| privacy_scan_zero_hits | PASS | 125 files scanned; counts {"url": 0, "ipv4": 0, "email": 0, "uuid": 0, "secret": 0, "secret_assignment": 0, "personal_path": 0, "personal_name": 0, "hostname":  |
| no_code_block_over_40_lines | PASS | longest fenced block 0 lines |
| module_landings_14 | PASS | 14 technical modules; landings and traceability complete |
| api_receipt_route_set_equals_source | PASS | 73 method-route pairs in 52 route files equal the exported handlers of the source |
| api_handler_line_cited | PASS | 73 of 73 contracts cite the exact handler line |
| schema_reconciliation_22_226_44 | PASS | 22 tables, 226 columns, 44 function signatures from 14 migrations (guarded ALTER columns included) |
| sidebar_groups_all_pages | PASS | headings ['Business', 'Technical', 'Reference', 'Decisions']; 51 of 51 pages linked |
| citations_resolve_to_pinned_source | PASS | 1236 path:line citations checked |
| scanner_labelled_and_review_items_present | PASS | scanner pages labelled in progress / not yet released; scanner review items reconciled as UNKNOWN |
| no_unverifiable_source_references | PASS | no references to private brain notes, contract files or removed docs |
| wiki_page_count | PASS | 52 wiki pages (+ REPORT.md hand-off note); expected about 52 |
| semantic_canaries | PASS | 24 of 24 canaries pass |
## What is still UNKNOWN (live, UAT, hosted)
Hosted schema and policies, scheduler state, price and catalog freshness, backups, auth settings, behaviour under load, physical-device results, and the contents of the scanner review items.

## Sources
- `supabase/tests/uat_schema_gate.sql:34-63`
- `supabase/tests/rpc_execute_privileges.sql:6-53`
- `supabase/migrations/20260101000000_dbb_baseline.sql:73-85`
- `nextjs/src/app/api/library/add/route.js:67-71`
- `nextjs/src/app/api/health/route.js:22-33`
- `vercel.json:1-17`
