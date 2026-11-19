# Module — Accounts and seller eligibility

**Status: built in the released version.** Not a statement about the live system.

## In plain words
People create an account, sign in and manage their display name and light or dark theme. A seller adds private payment details (bank, account name, account number or DuitNow, optional QR images). Until those are complete the person can still manage their collection, but cannot put cards up for sale.

## Who uses it
Everyone (collectors, sellers, buyers).

## Typical journey
1. Register, sign in, or reset a forgotten password.
2. Open the profile page, set a display name and theme.
3. Sellers: fill in payment details once; they are shown to a buyer only when that buyer checks out.
4. Optionally deactivate the account (this signs the person out; it does not remove their offers).

## Key rules
- Only the owner can see or change their own profile and payment details.
- Payment details are self-entered and are not verified by DBB.
- Selling (single offers, Claim Sales, auctions) is blocked until the payment details are complete.

## Limits to be aware of
Deactivation is enforced on the main screens but not on every behind-the-scenes request, and it does not withdraw live offers.

## Go deeper
- Technical detail: [[Tech-Module-Accounts]]
- Requirements: [[Business-Requirements-Breakdown]]
- Terms: [[Business-Glossary]]
- Cross-module rules: [[Tech-System-Logic-Matrix]]

## Sources
- `nextjs/src/lib/merchantProfile.js:3-44`
- `nextjs/src/middleware.js:24-63`
- `nextjs/src/app/api/profile/merchant/route.js:75-120`
- `nextjs/src/app/api/profile/deactivate/route.js:8-29`
