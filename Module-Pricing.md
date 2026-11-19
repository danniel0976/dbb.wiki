# Module — Reference prices and collection estimates

**Status: built in the released version.** Not a statement about the live system.

## In plain words
DBB reads a CardKingdom dollar reference for each printing and finish and turns it into an offered ringgit price: dollar reference multiplied by the seller's chosen factor (2.5, 2.8 or 3.0), rounded to the nearest RM 0.50. A missing reference is shown as unavailable, never as free.

## Who uses it
Sellers choosing a factor; buyers seeing tile and cart prices.

## Typical journey
1. A seller sees the reference and the three possible offered prices.
2. Buyers see the offered price on tiles and in the cart.
3. At checkout the current price is checked again and copied onto the order line.

## Key rules
- Normal, foil and etched prices are separate.
- Price estimates are not commitments; the order line price is.
- A price of zero or less blocks checkout.

## Limits to be aware of
The collection value estimate exists on the server but no screen in the released version shows it. How often the underlying price file is refreshed is not known from the code.

## Go deeper
- Technical detail: [[Tech-Module-Pricing]]
- Requirements: [[Business-Requirements-Selling]]
- Rules: [[Business-Rules-and-Pricing]]
- Terms: [[Business-Glossary]]

## Sources
- `nextjs/src/lib/pricingCache.js:42-83`
- `nextjs/src/app/api/pricing/route.js:18-106`
- `nextjs/src/app/api/pricing/batch/route.js:14-62`
