# Module — Singles marketplace and discovery

**Status: built in the released version.** Not a statement about the live system.

## In plain words
Singles are individual cards offered for sale for a limited time. Buyers browse the Bazaar and the home page, filter and sort, view the seller and a real photo of the card, and add copies to the cart. Sellers offer chosen copies at one of three price factors and choose how long the offer lasts.

## Who uses it
Sellers creating offers; buyers browsing.

## Typical journey
1. Seller opens a card, adds a real condition photo, picks a price factor (2.5, 2.8 or 3.0), the number of copies and a duration (1, 3, 6, 12 or 24 hours).
2. Buyers find the card in the Bazaar and open the detail view to see sellers and their condition photo on request.
3. Buyer adds copies to the cart ([[Module-Cart-Checkout]]).

## Key rules
- A condition photo and complete payment details are required to create an offer.
- A seller cannot offer more copies than they own.
- One card can have one active offer; creating a new one replaces the old one.
- Offers expire; expired offers disappear from the Bazaar.
- A seller cannot change an offer while an order is waiting on it.

## Go deeper
- Technical detail: [[Tech-Module-Listings]]
- Requirements: [[Business-Requirements-Selling]]
- Terms: [[Business-Glossary]]
- Cross-module rules: [[Tech-System-Logic-Matrix]]

## Sources
- `nextjs/src/app/api/listings/route.js:51-457`
- `nextjs/src/app/api/listings/[id]/route.js:15-174`
- `nextjs/src/lib/stockErrors.js:3-19`
