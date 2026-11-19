# Module — Condition photos and sale-image export

**Status: built in the released version.** Not a statement about the live system.

## In plain words
A seller takes a real photo of the physical card to prove its condition. A photo is required before a card can be offered. Separately, a seller can make a promotional sale image in the browser (card, price, details); DBB remembers the price and photo version used but never stores the generated picture.

## Who uses it
Sellers.

## Typical journey
1. Open the card, take or retake the condition photo (up to 500 KB after processing).
2. Offer the card (single offer, Claim Sale).
3. Optionally open the sale-image maker, choose a price factor, review and download or share the image yourself.

## Key rules
- The photo belongs to the card, not the offer: it stays when the offer ends or is removed.
- Replacing the photo or changing the card's condition or finish makes any remembered sale-image details invalid.
- If the card, photo or price changes while the image is being generated, the save is refused and the maker is refreshed.
- DBB never posts to social media for the seller.

## Limits to be aware of
Deleting a photo does not withdraw an offer that already exists; the photo is only checked when an offer is created.

## Go deeper
- Technical detail: [[Tech-Module-Photos-Export]]
- Requirements: [[Business-Requirements-Selling]]
- Terms: [[Business-Glossary]]
- Pricing used by the image: [[Module-Pricing]]

## Sources
- `nextjs/src/app/api/photos/confirm/route.js:23-116`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:228-310`
- `supabase/migrations/20260717010000_phase40_expand.sql:17-258`
