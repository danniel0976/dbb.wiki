# Progress

**Regeneration of the functional specification (stages a, b and c) against the released version (`main` 34cf0b6).** Resumable checkpoint written by the documentation run; the same text is the final state of this run.

## Stage a — contracts (done)
- All 52 route files and 73 method-route pairs have written contracts (inputs, outputs, nullable cases, bounds, error mappings, effective permissions, database dependencies, sources). Receipt: `API-Contract-Verification.json`; the route set equals the exported handlers of the source exactly.
- Final migration chain read in full (14 migrations): 22 tables, 226 columns, 44 function signatures, final policies, grants and function execute rights ([[Tech-Data-Dictionary]], [[Tech-Permissions-Matrix]]).
- Assumptions that replace earlier requests for a decision are in [[Open-Decisions]].

## Stage b — traceability and navigation (done)
- Every technical module page has a Traceability section: screen → component → API → data or RPC → existing tests, with honest "no caller" and "no test" cases.
- A landing page exists for each of the 14 modules; [[Home]] and the sidebar group all pages; links use only the wiki page syntax.
- Cross-module matrix and component map refreshed ([[Tech-System-Logic-Matrix]], [[Tech-Component-Usage-Map]]).

## Stage c — consistency (done)
- Scanner pages are labelled in progress / not yet released and describe the plan at business level only; the scanner review items are recorded as UNKNOWN ([[Tech-Module-Add-Scanner]], [[COVERAGE]]).
- Auction reachability and the Claim Sale title rule were reconciled against real callers and constraints.
- Privacy, link, source-section, code-block, name-preservation and canary checks are recorded in [[COVERAGE]] and in `GATES.json`.

## Not done / still unknown
Live behaviour, hosted schema, schedules, physical device results and the scanner review contents (see [[COVERAGE]]). No test, build, installation, network call or publication was performed.

## Resume instructions
Run `tools/build_contracts.py`, then `tools/make_pages.py`, then `tools/gates.py`. Templates for the pages are in `tools/src_pages/`.

## Sources
- `supabase/tests/uat_schema_gate.sql:34-63`
- `supabase/tests/rpc_execute_privileges.sql:6-53`
- `nextjs/src/app/api/orders/[id]/transition/route.js:13-42`
- `nextjs/src/middleware.js:24-63`
