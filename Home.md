# DBB functional specifications — Home

**Documentation of the released version (`main` 34cf0b6).** It is documentation, not a release approval and not a claim that every feature is live. The camera scanner is **in progress and not yet released**; auctions exist on the server only.

## Start here
| If you are | Read in this order |
|---|---|
| A business reader or product owner | [[Business-Overview]] → [[Business-User-Journeys]] → [[Business-Requirements-Breakdown]] → [[Business-Rules-and-Pricing]] → [[Business-Glossary]] → [[Open-Decisions]] |
| An engineer or verifier | [[Tech-Architecture]] → the module you need (table below) → [[Tech-System-Logic-Matrix]] → [[Tech-API-Reference]] → [[Tech-Data-Model]] → [[Tech-Permissions-Matrix]] |
| A tester | [[Tech-Testing-and-CI]] → the Traceability section of each module page → [[Tech-Component-Usage-Map]] |
| An operator | [[Tech-Operations]] → [[Module-Operations]] → [[Tech-Security-and-Privacy]] |
| Reviewing coverage | [[COVERAGE]] and [[PROGRESS]] |

## Status legend
- **CONFIRMED:** inspected in source at the pinned revision; not a live-system or test-result claim.
- **INFERRED:** reasoned from source or proposed wording; not accepted scope.
- **UNKNOWN:** the evidence does not establish it.
- **Built:** present in the released source. **Partial:** incomplete or without a reachable screen. **Not released:** in progress elsewhere.

## Module map
Each module has a plain-language landing page, a technical page (with the full API contracts and a Traceability section) and a requirements page.

| Module | Landing | Technical | Requirements |
|---|---|---|---|
| Accounts and seller eligibility | [[Module-Accounts]] | [[Tech-Module-Accounts]] | [[Business-Requirements-Breakdown]] |
| Catalog and search | [[Module-Catalog]] | [[Tech-Module-Catalog]] | [[Business-Requirements-Breakdown]] |
| Collection, binders and selection | [[Module-Library]] | [[Tech-Module-Library]] | [[Business-Requirements-Breakdown]] |
| Manual add and camera scanner (scanner not released) | [[Module-Add-Scanner]] | [[Tech-Module-Add-Scanner]] | [[Business-Requirements-Breakdown]] |
| Collection-file import | [[Module-Import]] | [[Tech-Module-Import]] | [[Business-Requirements-Support]] |
| Singles marketplace and discovery | [[Module-Listings]] | [[Tech-Module-Listings]] | [[Business-Requirements-Selling]] |
| Claim Sales | [[Module-Claim-Sales]] | [[Tech-Module-Claim-Sales]] | [[Business-Requirements-Selling]] |
| Reference prices and collection estimates | [[Module-Pricing]] | [[Tech-Module-Pricing]] | [[Business-Requirements-Selling]] |
| Cart and checkout | [[Module-Cart-Checkout]] | [[Tech-Module-Cart-Checkout]] | [[Business-Requirements-Buying]] |
| Order tracking and disputes | [[Module-Orders]] | [[Tech-Module-Orders]] | [[Business-Requirements-Buying]] |
| Condition photos and sale-image export | [[Module-Photos-Export]] | [[Tech-Module-Photos-Export]] | [[Business-Requirements-Selling]] |
| Following and activity | [[Module-Follows]] | [[Tech-Module-Follows]] | [[Business-Requirements-Support]] |
| Auctions and whole-lot sales (server only) | [[Module-Auctions]] | [[Tech-Module-Auctions]] | [[Business-Requirements-Buying]] |
| Catalog refresh, expiry and operator support | [[Module-Operations]] | [[Tech-Module-Operations]] | [[Business-Requirements-Support]] |

## Reference pages
[[Tech-API-Reference]] (all 73 method-route pairs), [[Tech-API-Error-Catalog]], [[Tech-Data-Model]], [[Tech-Data-Dictionary]] (22 tables, 226 columns, 44 functions), [[Tech-Permissions-Matrix]], [[Tech-System-Logic-Matrix]], [[Tech-Component-Usage-Map]], [[Tech-Security-and-Privacy]], [[Tech-Testing-and-CI]], [[Tech-Operations]], [[Business-Glossary]].

## Evidence and privacy boundaries
Source citations such as `nextjs/src/...:line` and `supabase/migrations/...:line` refer to the released revision and are plain code references, not links. This wiki contains no personal data, keys, hosted addresses or credentials. Current code takes precedence over dated notes. No application test, build, installation, network call or publication was part of producing it.

## Sources
- `nextjs/src/app/api/checkout/route.js:133-299`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:1-54`
- `supabase/tests/uat_schema_gate.sql:34-63`
- `vercel.json:1-17`
