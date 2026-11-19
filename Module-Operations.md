# Module — Catalog refresh, expiry and operator support

**Status: partly built; live schedules unknown.** There is no administrator screen.

## In plain words
Behind the scenes DBB needs three housekeeping jobs: keep the card reference list and prices fresh, expire offers on time, and check the service is alive. In the released code the last two are small routes and the first is a set of operator scripts.

## Who uses it
The operator (not an end user).

## What exists
- A health route that a scheduler can call to keep the database awake; it still reads an older card table, so its answer may not reflect the current data.
- An expiry route that, with the right secret, closes finished offers in batches of 200.
- Scripts to import the card list and build the price file.
- Buyers' cart views also trigger the same expiry cleanup, so it happens opportunistically.

## Key rules
- The expiry route refuses requests without the scheduler secret.
- Expiring a Claim Sale also expires its offers and frees their reserved copies.

## Limits to be aware of
Nothing in the released repository schedules the expiry sweep. A daily keep-alive on the health route was added after this release (per the project record). Backups, alerting and price freshness are not documented by the code.

## Go deeper
- Technical detail: [[Tech-Module-Operations]]
- Requirements: [[Business-Requirements-Support]]
- Terms: [[Business-Glossary]]
- Operations overview: [[Tech-Operations]]

## Sources
- `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:10-30`
- `nextjs/src/app/api/health/route.js:9-93`
- `vercel.json:1-17`
