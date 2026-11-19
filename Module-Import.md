# Module — Collection-file import

**Status: built in the released version.** Not a statement about the live system.

## In plain words
A person uploads a collection export file (ManaBox CSV) and names a new binder. DBB reads the rows, adds the cards and reports how many were added, merged into existing rows, or skipped (with a reason for each skipped line).

## Who uses it
Collectors bringing an existing collection into DBB.

## Typical journey
1. Open Import and choose the file (up to 5 MB).
2. Name the new binder.
3. Review the result: added, merged and skipped lines.

## Key rules
- Every import goes into a new binder; importing into an existing binder is refused.
- Rows without a valid card identifier or that cannot be found are skipped and listed.
- Unknown conditions are treated as Near Mint.

## Limits to be aware of
An import is not all-or-nothing. If part of it fails, the cards that were saved stay, the result can still look successful, and the new binder remains even if it ends up empty. Importing the same file twice makes two binders.

## Go deeper
- Technical detail: [[Tech-Module-Import]]
- Requirements: [[Business-Requirements-Support]]
- Terms: [[Business-Glossary]]
- Cross-module rules: [[Tech-System-Logic-Matrix]]

## Sources
- `nextjs/src/app/api/import/manabox/route.js:25-200`
- `nextjs/src/lib/manabox.js:1-85`
