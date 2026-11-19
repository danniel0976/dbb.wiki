# Module — Collection, binders and selection

**Status: built in the released version.** Not a statement about the live system.

## In plain words
The library is a person's private collection. Cards live in named binders (every account starts with a default binder called General). People filter and sort, edit copies, finish and condition, star favourites, move cards between binders, merge binders and delete.

## Who uses it
Collectors and sellers.

## Typical journey
1. Open Library, pick a binder.
2. Filter by name, colour, rarity, set and more; sort.
3. Select several cards (or all matches) and star, move, delete or offer them for sale.
4. Open a card to change copies, finish or condition, add a photo, or put it on sale.

## Key rules
- Each copy row is unique by binder, printing, finish, condition and language.
- You cannot reduce copies below what is currently offered, and you cannot delete a card that is on sale.
- The default binder cannot be deleted; deleting any other binder deletes its cards.
- Bulk actions work on the explicit selection; bulk delete and star run in batches.

## Limits to be aware of
Merging a very large binder is risky until the move is made batch-safe (see the technical page). Bulk delete does not check listings or clean up photos the way single delete does.

## Go deeper
- Technical detail: [[Tech-Module-Library]]
- Requirements: [[Business-Requirements-Breakdown]]
- Terms: [[Business-Glossary]]
- Cross-module rules: [[Tech-System-Logic-Matrix]]

## Sources
- `nextjs/src/app/api/library/route.js:5-57`
- `nextjs/src/app/api/library/bulk/route.js:13-109`
- `nextjs/src/app/api/binders/merge/route.js:12-86`
- `supabase/migrations/20260101000000_dbb_baseline.sql:49-109`
