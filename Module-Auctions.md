# Module — Auctions and whole-lot sales

**Status: server side built; NO user interface in the released version.** Auctions cannot be used by sellers or buyers of the released app.

## In plain words
The server can run a timed auction for a whole lot of photographed cards: the seller drafts and publishes the lot; buyers bid in whole ringgit; there may be a buyout price; the winner has 24 hours to claim; an unclaimed or unsold lot can be relisted. The whole lot is bought as one unit, unlike a Claim Sale. No screen in the released app links to any of this.

## Who would use it
Sellers with a complete payment profile and buyers (if and when a screen exists).

## What the rules are
- Title 3 to 60 characters without web addresses, phone numbers, handles or some words.
- Up to 20 different cards and 100 copies in a lot; each needs a condition photo.
- Starting bid and buyout are whole ringgit between 1 and 99999; the buyout must be above the start.
- Durations 1, 3, 6, 12 or 24 hours; one manual extension of 15, 30 or 60 minutes; optional soft close that adds time to late bids (up to 15 minutes in total).
- Sellers cannot bid on or buy their own lot and cannot cancel a published auction.
- Bidder identities are hidden (positional labels only).
- A winning bid or buyout creates a normal pickup order; the price is split across the lot's lines.

## Limits to be aware of
Auctions stay "partial" until a user interface exists. Ended auctions are settled only when someone touches them, because nothing schedules the settlement function.

## Go deeper
- Technical detail: [[Tech-Module-Auctions]]
- Requirements: [[Business-Requirements-Buying]]
- Terms: [[Business-Glossary]]
- Decisions: [[Open-Decisions]]

## Sources
- `nextjs/src/app/api/auctions/route.js:26-282`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:99-585`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:139-183`
