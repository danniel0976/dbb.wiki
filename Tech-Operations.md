# Technical FSD — Operations

**Released version (`main` 34cf0b6).** CONFIRMED source and configuration; live state UNKNOWN. No credentials, hosts or personal values belong on this page.

## Deployment model
- Build settings in `vercel.json:1-17`: install and build run from the `nextjs` folder; deployments are switched on for `main` and `checkpoint` and off for feature, fix, chore, docs, test, refactor, perf and hotfix branches.
- The hosted application, the hosted database and storage are separate release surfaces; a code build never applies or proves a database change. Migration order and the expand/contract split are in [[Tech-Data-Model]].
- Branch policy in source CI: pushes and pull requests to `main` and `checkpoint` ([[Tech-Testing-and-CI]]).

## Scheduled work
| Job | Defined in source at this revision? | Notes |
|---|---|---|
| Expiry sweep (`/api/maintenance/phase45c-expiry`) | No schedule in `vercel.json`; the route comment says hourly | Needs a bearer secret; sweeps 200 per call |
| Database keep-alive on `/api/health` | No; added after this revision (daily at 03:00 UTC per the project record) | Health still reads the legacy `cards` table |
| Auction settlement (`settle_expired_auctions`) | No caller anywhere | Auctions settle lazily; no user interface exists anyway |
| Catalog and price refresh | Operator scripts only | Cadence and freshness UNKNOWN |

## Reference data
- The catalog (`card_index`) is filled by `nextjs/scripts/import-catalog.mjs` or equivalent operator action; nothing in the released migrations provides staging or atomic publish.
- Prices: `scripts/build-price-cache.js` builds the JSON object the application reads from storage; the application reloads it after 24 hours of process memory age, which says nothing about how fresh the object is (`nextjs/src/lib/pricingCache.js:7,42-51`).
- Buckets created by migrations: `card-photos`, `merchant-payment-qr` (private). The public price-cache bucket is not created by the chain (UNKNOWN).

## Backups and recovery
Source control is not a data backup. Backup cadence, retention, storage coverage and restore exercises are UNKNOWN. Nothing is invented from older setup notes.

## Operator checklist (proposed, INFERRED)
1. Confirm the exact revision and migration state read-only before any change.
2. Check health with the understanding that it reads a legacy table; add a check of a current table.
3. Confirm the expiry sweep is actually scheduled (the repository does not schedule it).
4. Verify price and catalog freshness from their data, not from cache age.
5. Keep a verified backup before any approved release; do not use production records in local fixtures.

## Historical sources
Older setup, deployment and architecture notes describe a retired schema, a separate exchange-rate model and a different branch flow; they disagree with the current source and are not used as fact here.

See [[Tech-Module-Operations]], [[Tech-Security-and-Privacy]] and [[Open-Decisions]].

## Sources
- `vercel.json:1-17`
- `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:7-15`
- `nextjs/src/app/api/health/route.js:6-9`
- `nextjs/src/lib/pricingCache.js:5-52`
- `scripts/build-price-cache.js`
- `nextjs/scripts/import-catalog.mjs`
