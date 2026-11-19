# Business FSD — Requirements: support

**Released version (`main` 34cf0b6).** Statuses and wording as in [[Business-Requirements-Breakdown]]. Priorities and acceptance are INFERRED.

Pages: [[Business-Requirements-Breakdown]] · [[Business-Requirements-Selling]] · [[Business-Requirements-Buying]] · [[Business-Requirements-Support]].

## Collection-file import
[[Module-Import]]; technical [[Tech-Module-Import]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-import-01 | Import a collection file into a new binder. | High | Built | Importing into an existing binder is refused; added, merged and skipped lines are reported. |
| BR-import-02 | Show incomplete imports honestly. | High | Partial | A failed chunk must not look like a full success; today it can (gap). |
| BR-import-03 | Importing the same file twice is not harmful. | Low | Partial | Each import creates a new binder with full copies (no duplicate protection across binders). |

## Following and activity
[[Module-Follows]]; technical [[Tech-Module-Follows]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-follows-01 | Follow a seller or active sale without buying. | Medium | Built | Repeating a follow is harmless; self-follow, own-auction follow and ended-sale follow are refused. |
| BR-follows-02 | Show followed items without promising notifications. | Medium | Built | The profile lists followed items; a follow reserves nothing and sends nothing. |
| BR-follows-03 | A failure to read follows is visible. | Low | Partial | A read failure shows "none" (gap). |

## Catalog refresh, expiry and operator support
[[Module-Operations]]; technical [[Tech-Module-Operations]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-operations-01 | Expire offers on time without breaking stock. | High | Partial | The expiry route and the cart read both sweep expired offers; nothing in the repository schedules the route. |
| BR-operations-02 | Keep the card list and prices fresh. | High | Partial | Operator scripts exist; schedule, freshness checks and alerts are not defined in the release. |
| BR-operations-03 | A health check reflects the real data store. | Medium | Partial | The health route reads an older card table that the release does not create (gap). |

## Sources
- `nextjs/src/app/api/import/manabox/route.js:25-200`
- `nextjs/src/app/api/follows/route.js:24-424`
- `supabase/migrations/20260101000000_dbb_baseline.sql:641-653`
- `nextjs/src/app/api/health/route.js:9-93`
- `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:10-30`
- `vercel.json:1-17`
