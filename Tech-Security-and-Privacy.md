# Technical FSD — Security and privacy

**Released version (`main` 34cf0b6).** CONFIRMED source boundaries; this is not a security certification or a live audit. Terms are defined in [[Tech-Architecture]]; permission detail in [[Tech-Permissions-Matrix]].

## Identity and permission
- A server-validated session gates private collection, cart, account and order operations. The middleware protects six path prefixes; it does not make every API private, and every API route does its own check (`nextjs/src/middleware.js:27-38`).
- Public routes: marketplace reads (active unexpired offers), seller popup (name and member-since), condition proof (short-lived signed access), Claim Sale list and detail, pricing, the card image proxy, health, and the callback and sign-out routes.
- Authentication is separate from authorization: owner, buyer, seller or winner checks follow in the handler and again in the database function for stock-changing writes.
- The privileged client bypasses row-level security. Every use in the released routes is preceded by a caller check and scoped by the caller id (see contracts); the privileged key is read only on the server (`process.env` in route handlers).

## What is exposed to whom
| Data | Exposure |
|---|---|
| Seller payment details (bank, account, DuitNow, instructions, QR) | Owner's own profile read; the buyer in their own checkout, auction buyout or auction claim response (QR access valid 300 seconds, no-store caching). Not in order lists. |
| Seller identity on listings | Seller id and display name appear in the card listings route, the seller popup and the cart; the browse route shows only a count of sellers per card. |
| Bidder identities | Never returned; positional labels only. |
| Follows | Application shows only the caller's follows, but any signed-in user can read all follow rows directly (policy). |
| Condition photos | Private bucket; only server-signed short-lived access; buyers see them through the condition-proof route for active offers. |
| Imported CSV | Parsed in request memory; resulting rows become collection data. |
| Sale-image pixels | Generated in the browser; the server stores only price and photo version. |

## Secret and error handling
- No route returns credentials. The export commit token is signed with the privileged key (coupling noted in [[Tech-Module-Photos-Export]]).
- The scheduler route compares a bearer value with a server environment value using a plain string comparison (not timing-safe) (`nextjs/src/app/api/maintenance/phase45c-expiry/route.js:11-15`).
- Stable codes are the direction but not uniform: catalog search, manual add, library edit, binders, profile and import creation still return database text; pricing returns the cache error message; health returns upstream text (`nextjs/src/app/api/health/route.js:35-45`). These are privacy gaps, not evidence of a leak.
- The callback `next` redirect target is not validated; the card image proxy interpolates raw query values into an upstream search (both INFERRED risks, CONFIRMED code).

## Deactivation
Enforced only by the middleware on six prefixes; offers and carts are untouched; other API routes ignore it ([[Tech-Module-Accounts]]).

## Abuse and limits
No rate limiting exists in any released route (CONFIRMED by absence). Public routes that fetch external data (`refresh=true` on pricing, the image proxy) can be called repeatedly by anyone.

## UNKNOWN
Hosted auth settings, hosted policies and storage settings, backup protection, log contents and retention, and any web-application firewall or edge limits.

## Sources
- `nextjs/src/middleware.js:24-63`
- `nextjs/src/app/api/maintenance/phase45c-expiry/route.js:10-30`
- `nextjs/src/app/api/checkout/route.js:68-117`
- `nextjs/src/app/api/health/route.js:35-45`
- `nextjs/src/app/auth/callback/route.js:5-31`
- `nextjs/src/app/api/scryfall/route.js:16-23`
- `supabase/migrations/20260101000000_dbb_baseline.sql:651-653`
