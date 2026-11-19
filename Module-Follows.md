# Module — Following and activity

**Status: built in the released version.** Not a statement about the live system.

## In plain words
Signed-in people can follow a seller or an active Claim Sale (the server also supports following an auction, but there is no screen for it). The profile page lists what a person follows. Following is a bookmark only: it does not reserve cards and does not send messages.

## Who uses it
Buyers and sellers.

## Typical journey
1. Press Follow on a Claim Sale or a seller's popup.
2. Open the profile to see everything followed.
3. Unfollow from the same places.

## Key rules
- You cannot follow yourself or your own auction.
- Ended or expired sales cannot be followed.
- Following twice is harmless.
- Cancelling a Claim Sale removes its followers.

## Limits to be aware of
If the server cannot read a person's follows, the screen shows "none" instead of an error. No notifications exist in the released version.

## Go deeper
- Technical detail: [[Tech-Module-Follows]]
- Requirements: [[Business-Requirements-Support]]
- Terms: [[Business-Glossary]]
- Related: [[Module-Claim-Sales]]

## Sources
- `nextjs/src/app/api/follows/route.js:24-424`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:263-294`
