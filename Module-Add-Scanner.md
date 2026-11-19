# Module — Manual add and camera scanner

**Status: manual add is built. The camera scanner is IN PROGRESS and NOT YET RELEASED.**

## In plain words
Manual add lets a person search for a card, choose the printing and add chosen copies to a binder. The camera scanner is a feature still being built: the idea is to scan a card, add it to a temporary shelf, and confirm the whole shelf in one batch. Image-first matching is planned. None of the scanner is in the released product.

## Who uses it
Collectors building their library.

## Typical journey (manual add, released)
1. Open Add card and search.
2. Choose the printing, copies, finish and condition.
3. Confirm; the copies are added to the chosen binder.

## Key rules
- You choose the binder; it must be yours.
- Adding the same printing, finish and condition again adds to the existing row.
- Sending the same add twice adds the copies twice (there is no duplicate protection yet).

## Scanner (not released)
Described only at business level: scan, add to the shelf, confirm in one batch. Details, accuracy targets and reviews are tracked separately and are not claimed here.

## Go deeper
- Technical detail: [[Tech-Module-Add-Scanner]]
- Requirements: [[Business-Requirements-Breakdown]]
- Terms: [[Business-Glossary]]
- Progress and open items: [[COVERAGE]]

## Sources
- `nextjs/src/app/api/library/add/route.js:15-102`
- `nextjs/src/components/AddCardModal.js:650`
