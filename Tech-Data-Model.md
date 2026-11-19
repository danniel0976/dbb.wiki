# Technical FSD — Data model and migration chain

**Released version (`main` 34cf0b6).** CONFIRMED source schema; the hosted database and its migration ledger are UNKNOWN. This page lists the migration chain, the tables and how they relate. Columns, types and defaults are in [[Tech-Data-Dictionary]]; access rules in [[Tech-Permissions-Matrix]].

## Reconciliation (what the reader counts)
22 tables, 226 columns and 44 function signatures across 14 migrations; 73 method-route pairs in 52 route files.

How it is counted: `tools/sqlscan.py` splits the 14 migrations into statements while respecting single quotes, double quotes and dollar-quoted bodies (so a `--` inside a quoted `COMMENT` is not treated as a comment), reads every `CREATE TABLE`, every `ALTER TABLE ... ADD COLUMN` and `DROP COLUMN` — including the ones hidden inside guarded `DO` blocks — and every `CREATE FUNCTION` signature. Result: **22 tables, 226 columns, 44 function signatures**. The expected function inventory is the same 44 listed in `supabase/tests/rpc_execute_privileges.sql:6-53`. A table count alone would not catch the guarded columns: `order_items` gains `price_source`, `auction_id`, `auction_item_id` and `finish` this way, `auction_items` swaps `foil` for `finish`, and `checkout_requests` gains `request_fingerprint` and `result_code` by plain `ALTER`.

## Ordered migration chain (released)
1. `20260101000000_dbb_baseline.sql` — baseline squash: profiles, binders, card_index, library_cards, listings, cart_items, card_photos, claim_sales, follows, card_hashes and the first functions and policies.
2. `20260716000000_phase39_orders.sql` — merchant profile fields, pickup locations, orders, order items, checkout requests, events, cancellation requests, no-show reports; checkout, transition, request and report functions.
3. `20260717010000_phase40_expand.sql` — export snapshots; service functions for photo promotion, card edits and snapshot save.
4. `20260717011500_phase40_contract.sql` — removes client write paths on photos.
5. `20260718000000_phase41_search_sort_hardening.sql` — generated rarity rank; catalog read policy retargeted.
6. `20260724000000_phase45_auctions_expand.sql` — reservations, auctions, auction items, bids; follows get an auction target; order items get auction columns (guarded block).
7. `20260724000001_phase45_auctions_rpcs.sql` — auction functions; finish columns (guarded block).
8. `20260726000000_phase45c_cart_hardening.sql` — quantity-aware cart, lifecycle and checkout functions, reservation triggers.
9. `20260726000001_phase45c_cart_hardening_contract.sql` — closes client writes on the cart.
10. `20260727000000_phase45c_claim_sale_lifecycle_contract.sql` — closes client writes on Claim Sales.
11. `20260727000001_phase45c_protect_reserved_listing_identity.sql` — repairs the reserved-listing guard.
12. `20260803000000_phase45c_auction_idempotency_contract.sql` — binds auction checkout keys to intent.
13. `20260803000001_phase45c_transition_order_reconciliation.sql` — final order transition function.
14. `20261015000000_private_writer_rpc_execute.sql` — hardening: destination-owner guard on binder moves and revocation of execute rights on all remaining private writers.

The test gate expects exactly these 14 versions (`supabase/tests/uat_schema_gate.sql:34-63`). Neither a catalog-refresh migration nor any scanner migration is part of this chain.

## Tables and relationships
| Table | Purpose | Key relationships |
|---|---|---|
| profiles | One per sign-in identity; display data, theme, deactivation, private seller payment fields | id = auth user; parent of most tables |
| binders | Named containers of copies | owner → profiles; one default per owner |
| card_index | Shared catalog of printings | referenced by library_cards |
| library_cards | Owned copies | owner, binder, printing; unique per owner, binder, printing, finish, condition, language |
| listings | Timed offers of copies | library card (unique), optional claim sale |
| claim_sales | Named group of listings | owner; featured listing |
| cart_items | Buyer intent (non-reserving) | buyer, listing; unique pair |
| card_photos | One condition photo per library row | library card (unique), owner |
| fb_export_snapshots | Remembered sale-image price and photo version | tied to the card owner and exact photo path |
| follows | Seller, Claim Sale or auction follows | exactly one target per row |
| pickup_locations | Active pickup points | referenced by orders |
| orders | Seller-grouped orders | buyer, seller, pickup location |
| order_items | Order lines with card snapshots | order; optional listing, library card, auction, auction item |
| order_events | Audit trail | order, actor |
| order_cancellation_requests | Buyer cancellation requests | order; one open per order |
| order_no_show_reports | Participant reports | order; unique per reporter and type |
| checkout_requests | Idempotent checkout and auction checkout log | buyer; unique key; fingerprint; result code |
| marketplace_card_reservations | Shared stock ledger | library card; source kind listing, auction or order |
| auctions | Whole-lot auctions | seller; winner; relist lineage |
| auction_items | Lot lines with immutable card snapshot | auction; optional library card |
| auction_bids | Append-only bids | auction, bidder |
| card_hashes | Image-hash index (unused by any released route) | printing id as text |

## Final-definition rules
- Later migrations replace shared functions; read the last definition. The final `transition_order` is in migration 13, the final auction checkouts in migration 12, the final `checkout_orders` (5 arguments) in migration 8, and the final `move_library_cards` in migration 14.
- Expand migrations come before the application rollout and contract migrations after; do not read the chain as a single replay recipe for a live database.
- Untimestamped legacy SQL files under `supabase/` are provenance, not part of the chain; the obsolete foil-pricing file targets the retired `cards` table and is excluded by the baseline.
- The retired `cards` table is not defined anywhere in the chain, yet `GET /api/health` reads it ([[Tech-Module-Operations]]).
- Storage buckets created by migrations: `card-photos` and `merchant-payment-qr` (both private). The price cache bucket `price-cache` is read as public but is not created by the chain (UNKNOWN who creates it).

## Known gaps
- Hosted schema parity and the migration ledger are UNKNOWN; they should be reconciled read-only before any release.
- Two guarded changes were designed for safe re-run on any starting point; their end state on a hosted database that missed an earlier step is UNKNOWN.
- `order_items.finish` defaults to normal for single-listing orders ([[Tech-Module-Cart-Checkout]]).

## Sources
- `supabase/migrations/20260101000000_dbb_baseline.sql:1-704`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:314-391`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:6-55`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:1-54`
- `supabase/tests/uat_schema_gate.sql:34-63`
- `supabase/tests/rpc_execute_privileges.sql:6-53`
- `tools/sqlscan.py` (this wiki's reader)
