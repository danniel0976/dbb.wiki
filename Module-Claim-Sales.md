# Module — Claim Sales

**Status: built in the released version.** Not a statement about the live system.

## In plain words
A Claim Sale is a named, timed group of a seller's cards shown together. Buyers can follow it and buy any of its cards; they do not have to buy the whole group. The seller can edit the description, pick a featured card, or cancel.

## Who uses it
Sellers grouping cards; buyers browsing for bundles.

## Typical journey
1. Seller selects photographed cards in the library and creates a Claim Sale with a title, duration (1 to 24 hours) and pickup delivery.
2. Buyers open the sale, follow it, and add the cards they want to the cart.
3. At the end, or on cancel, the sale's offers close.

## Key rules
- Every card needs a condition photo and must be owned by the seller.
- A card already offered elsewhere (another sale or a single offer) is not taken over; the creation is refused with the list of conflicts.
- Pickup is the only delivery option in the application.
- Titles should be 3 to 60 characters; today the form accepts shorter or longer titles and the save then fails (known gap).

## Go deeper
- Technical detail: [[Tech-Module-Claim-Sales]]
- Requirements: [[Business-Requirements-Selling]]
- Terms: [[Business-Glossary]]
- Cross-module rules: [[Tech-System-Logic-Matrix]]

## Sources
- `nextjs/src/app/api/claim-sales/route.js:242-490`
- `nextjs/src/app/api/claim-sales/[id]/cancel/route.js:11-50`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:305-306`
