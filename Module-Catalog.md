# Module — Catalog and search

**Status: built in the released version.** Not a statement about the live system.

## In plain words
The catalog is DBB's reference list of Magic: The Gathering printings. Signed-in people search it by name and other filters to find the exact printing (set and collector number) before adding a card.

## Who uses it
Collectors adding cards; sellers choosing the right printing.

## Typical journey
1. Open Add card, type part of a name or choose a filter.
2. See results grouped by card, each with its editions.
3. Pick the printing you own.

## Key rules
- Search needs a sign-in and at least one filter; an empty search returns nothing.
- The exact printing matters, not only the name.
- A separate public helper can look up a card image from a set code and number.

## Limits to be aware of
Where the catalog data comes from and how often it is refreshed is outside this release's code; it is not documented as a live service here.

## Go deeper
- Technical detail: [[Tech-Module-Catalog]]
- Requirements: [[Business-Requirements-Breakdown]]
- Terms: [[Business-Glossary]]
- Cross-module rules: [[Tech-System-Logic-Matrix]]

## Sources
- `nextjs/src/app/api/catalog/search/route.js:88-190`
- `supabase/migrations/20260101000000_dbb_baseline.sql:73-89`
- `nextjs/src/app/api/scryfall/route.js:3-78`
