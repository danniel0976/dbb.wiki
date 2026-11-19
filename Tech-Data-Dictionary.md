# Technical FSD — Data dictionary

**Released version (`main` 34cf0b6).** Generated from the 14 migrations by `tools/sqlscan.py` (quote- and dollar-quote-aware; guarded `ALTER` blocks included). 22 tables, 226 columns and 44 function signatures across 14 migrations; 73 method-route pairs in 52 route files. The "Definition as written" column is the source text of the column definition (type, null rules, default, inline constraint), shortened to 110 characters; table-level constraints (unique keys, composite foreign keys, checks) are described in [[Tech-Data-Model]] and in the module pages. "First defined at" is `file:line` of the statement that created the column; columns added by a guarded `DO` block cite the first line of that block's statement, which is the block start.

## Columns removed by the chain
- `auction_items.foil` (boolean) is dropped by the second auction migration inside a guarded block (`supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:6-13`) and replaced by `auction_items.finish` (text, normal / foil / etched). It does not appear below.

## Column dictionary
| Table | Column | Definition as written | First defined at |
|---|---|---|---|
| auction_bids | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260724000000_phase45_auctions_expand.sql:227` |
| auction_bids | auction_id | `uuid NOT NULL REFERENCES public.auctions(id) ON DELETE CASCADE` | `20260724000000_phase45_auctions_expand.sql:227` |
| auction_bids | bidder_id | `uuid NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE` | `20260724000000_phase45_auctions_expand.sql:227` |
| auction_bids | amount_myr | `integer NOT NULL` | `20260724000000_phase45_auctions_expand.sql:227` |
| auction_bids | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260724000000_phase45_auctions_expand.sql:227` |
| auction_items | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | auction_id | `uuid NOT NULL REFERENCES public.auctions(id) ON DELETE CASCADE` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | library_card_id | `uuid REFERENCES public.library_cards(id) ON DELETE SET NULL` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | quantity | `integer NOT NULL` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | scryfall_id | `text` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | card_name | `text NOT NULL` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | set_code | `text` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | set_name | `text` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | collector_number | `text` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | condition | `text` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | language | `text` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | allocation_weight_myr | `integer` | `20260724000000_phase45_auctions_expand.sql:199` |
| auction_items | finish | `text NOT NULL DEFAULT 'normal'` | `20260724000001_phase45_auctions_rpcs.sql:14` |
| auctions | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | seller_id | `uuid NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | title | `text NOT NULL` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | status | `text NOT NULL DEFAULT 'draft'` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | starting_bid_myr | `integer NOT NULL` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | buyout_myr | `integer` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | bid_increment | `text NOT NULL DEFAULT 'any'` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | duration_hours | `integer NOT NULL` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | published_at | `timestamptz` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | expires_at | `timestamptz` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | original_expires_at | `timestamptz` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | extension_minutes | `integer NOT NULL DEFAULT 0` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | extended_at | `timestamptz` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | extension_idempotency_key | `text` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | soft_close_enabled | `boolean NOT NULL DEFAULT false` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | soft_close_extension_minutes | `integer NOT NULL DEFAULT 0` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | current_bid_myr | `integer` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | current_bid_id | `uuid` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | bid_count | `integer NOT NULL DEFAULT 0` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | winner_id | `uuid REFERENCES public.profiles(id)` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | won_at | `timestamptz` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | settled_order_ids | `uuid[]` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | settled_at | `timestamptz` | `20260724000000_phase45_auctions_expand.sql:139` |
| auctions | relisted_from_auction_id | `uuid REFERENCES public.auctions(id)` | `20260724000000_phase45_auctions_expand.sql:139` |
| binders | id | `uuid primary key default gen_random_uuid()` | `20260101000000_dbb_baseline.sql:49` |
| binders | user_id | `uuid not null references public.profiles(id) on delete cascade` | `20260101000000_dbb_baseline.sql:49` |
| binders | name | `text not null check (char_length(name) between 1 and 60)` | `20260101000000_dbb_baseline.sql:49` |
| binders | description | `text` | `20260101000000_dbb_baseline.sql:49` |
| binders | is_default | `boolean not null default false` | `20260101000000_dbb_baseline.sql:49` |
| binders | created_at | `timestamptz not null default now()` | `20260101000000_dbb_baseline.sql:49` |
| card_hashes | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260101000000_dbb_baseline.sql:682` |
| card_hashes | scryfall_id | `text NOT NULL` | `20260101000000_dbb_baseline.sql:682` |
| card_hashes | phash | `bigint NOT NULL` | `20260101000000_dbb_baseline.sql:682` |
| card_hashes | image_uri | `text` | `20260101000000_dbb_baseline.sql:682` |
| card_hashes | created_at | `timestamptz DEFAULT now()` | `20260101000000_dbb_baseline.sql:682` |
| card_index | scryfall_id | `uuid primary key` | `20260101000000_dbb_baseline.sql:73` |
| card_index | name | `text not null` | `20260101000000_dbb_baseline.sql:73` |
| card_index | set_code | `text not null` | `20260101000000_dbb_baseline.sql:73` |
| card_index | set_name | `text` | `20260101000000_dbb_baseline.sql:73` |
| card_index | collector_number | `text not null` | `20260101000000_dbb_baseline.sql:73` |
| card_index | rarity | `text` | `20260101000000_dbb_baseline.sql:73` |
| card_index | colors | `text[] not null default '{}'` | `20260101000000_dbb_baseline.sql:73` |
| card_index | type_line | `text` | `20260101000000_dbb_baseline.sql:73` |
| card_index | cmc | `numeric(6,2)` | `20260101000000_dbb_baseline.sql:73` |
| card_index | mana_cost | `text` | `20260101000000_dbb_baseline.sql:73` |
| card_index | updated_at | `timestamptz not null default now()` | `20260101000000_dbb_baseline.sql:73` |
| card_index | image_uris | `jsonb` | `20260101000000_dbb_baseline.sql:291` |
| card_index | finishes | `text[] NOT NULL DEFAULT '{}'` | `20260101000000_dbb_baseline.sql:294` |
| card_index | rarity_rank | `smallint GENERATED ALWAYS AS ( CASE rarity WHEN 'common' THEN 10::smallint WHEN 'uncommon' THEN 20::smallin...` | `20260718000000_phase41_search_sort_hardening.sql:4` |
| card_photos | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260101000000_dbb_baseline.sql:435` |
| card_photos | user_id | `uuid NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:435` |
| card_photos | library_card_id | `uuid NOT NULL UNIQUE REFERENCES public.library_cards(id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:435` |
| card_photos | storage_path | `text NOT NULL` | `20260101000000_dbb_baseline.sql:435` |
| card_photos | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260101000000_dbb_baseline.sql:435` |
| cart_items | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260101000000_dbb_baseline.sql:256` |
| cart_items | user_id | `uuid NOT NULL REFERENCES auth.users (id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:256` |
| cart_items | listing_id | `uuid NOT NULL REFERENCES public.listings (id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:256` |
| cart_items | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260101000000_dbb_baseline.sql:256` |
| cart_items | quantity | `integer NOT NULL DEFAULT 1` | `20260726000000_phase45c_cart_hardening.sql:11` |
| cart_items | updated_at | `timestamptz NOT NULL DEFAULT now()` | `20260726000000_phase45c_cart_hardening.sql:11` |
| cart_items | version | `bigint NOT NULL DEFAULT 1` | `20260726000000_phase45c_cart_hardening.sql:11` |
| checkout_requests | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260716000000_phase39_orders.sql:132` |
| checkout_requests | buyer_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:132` |
| checkout_requests | idempotency_key | `uuid NOT NULL` | `20260716000000_phase39_orders.sql:132` |
| checkout_requests | status | `text NOT NULL DEFAULT 'processing' CHECK (status IN ('processing', 'completed'))` | `20260716000000_phase39_orders.sql:132` |
| checkout_requests | order_ids | `uuid[] NOT NULL DEFAULT '{}'` | `20260716000000_phase39_orders.sql:132` |
| checkout_requests | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:132` |
| checkout_requests | completed_at | `timestamptz` | `20260716000000_phase39_orders.sql:132` |
| checkout_requests | result_code | `text` | `20260724000001_phase45_auctions_rpcs.sql:53` |
| checkout_requests | request_fingerprint | `text` | `20260726000000_phase45c_cart_hardening.sql:25` |
| claim_sales | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | user_id | `uuid NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | title | `text NOT NULL` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | description | `text` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | set_code | `text` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | duration_hours | `integer NOT NULL CHECK (duration_hours BETWEEN 1 AND 24)` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | expires_at | `timestamptz NOT NULL` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | status | `text NOT NULL DEFAULT 'active' CHECK (status IN ('active','expired','cancelled'))` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | delivery_option | `text NOT NULL CHECK (delivery_option IN ('pickup','shipping','both'))` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260101000000_dbb_baseline.sql:618` |
| claim_sales | featured_listing_id | `uuid REFERENCES public.listings(id) ON DELETE SET NULL` | `20260726000000_phase45c_cart_hardening.sql:8` |
| fb_export_snapshots | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | user_id | `uuid NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | library_card_id | `uuid NOT NULL UNIQUE` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | multiplier | `numeric NOT NULL CHECK (multiplier > 0)` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | ckd_usd_snapshot | `numeric NOT NULL CHECK (ckd_usd_snapshot >= 0)` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | myr_price_snapshot | `numeric NOT NULL CHECK (myr_price_snapshot >= 0)` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | generation_id | `uuid NOT NULL` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | photo_storage_path | `text NOT NULL` | `20260717010000_phase40_expand.sql:17` |
| fb_export_snapshots | generated_at | `timestamptz NOT NULL DEFAULT now()` | `20260717010000_phase40_expand.sql:17` |
| follows | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260101000000_dbb_baseline.sql:641` |
| follows | follower_id | `uuid NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:641` |
| follows | followee_id | `uuid REFERENCES public.profiles(id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:641` |
| follows | claim_sale_id | `uuid REFERENCES public.claim_sales(id) ON DELETE CASCADE` | `20260101000000_dbb_baseline.sql:641` |
| follows | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260101000000_dbb_baseline.sql:641` |
| follows | auction_id | `uuid REFERENCES public.auctions(id) ON DELETE CASCADE` | `20260724000000_phase45_auctions_expand.sql:263` |
| library_cards | id | `uuid primary key default gen_random_uuid()` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | user_id | `uuid not null references public.profiles(id) on delete cascade` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | binder_id | `uuid not null references public.binders(id) on delete cascade` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | scryfall_id | `uuid not null references public.card_index(scryfall_id)` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | quantity | `int not null default 1 check (quantity between 1 and 9999)` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | foil | `text not null default 'normal' check (foil in ('normal','foil','etched'))` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | condition | `text not null default 'NM' check (condition in ('M','NM','LP','MP','HP','DMG'))` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | language | `text not null default 'en'` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | starred | `boolean not null default false` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | purchase_price | `numeric(10,2)` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | purchase_currency | `text` | `20260101000000_dbb_baseline.sql:92` |
| library_cards | date_added | `timestamptz not null default now()` | `20260101000000_dbb_baseline.sql:92` |
| listings | id | `uuid primary key default gen_random_uuid()` | `20260101000000_dbb_baseline.sql:198` |
| listings | user_id | `uuid not null references auth.users(id) on delete cascade` | `20260101000000_dbb_baseline.sql:198` |
| listings | library_card_id | `uuid not null references public.library_cards(id) on delete cascade` | `20260101000000_dbb_baseline.sql:198` |
| listings | multiplier | `numeric not null check (multiplier in (2.5, 2.8, 3.0))` | `20260101000000_dbb_baseline.sql:198` |
| listings | status | `text not null default 'active'` | `20260101000000_dbb_baseline.sql:198` |
| listings | created_at | `timestamptz not null default now()` | `20260101000000_dbb_baseline.sql:198` |
| listings | expires_at | `timestamptz` | `20260101000000_dbb_baseline.sql:408` |
| listings | claim_sale_id | `uuid REFERENCES public.claim_sales(id) ON DELETE SET NULL` | `20260101000000_dbb_baseline.sql:637` |
| listings | quantity | `integer NOT NULL DEFAULT 1` | `20260101000000_dbb_baseline.sql:663` |
| marketplace_card_reservations | library_card_id | `uuid NOT NULL REFERENCES public.library_cards(id)` | `20260724000000_phase45_auctions_expand.sql:32` |
| marketplace_card_reservations | owner_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260724000000_phase45_auctions_expand.sql:32` |
| marketplace_card_reservations | source_kind | `text NOT NULL CHECK (source_kind IN ('listing','auction','order'))` | `20260724000000_phase45_auctions_expand.sql:32` |
| marketplace_card_reservations | source_id | `uuid NOT NULL` | `20260724000000_phase45_auctions_expand.sql:32` |
| marketplace_card_reservations | reserved_quantity | `integer NOT NULL CHECK (reserved_quantity >= 1)` | `20260724000000_phase45_auctions_expand.sql:32` |
| marketplace_card_reservations | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260724000000_phase45_auctions_expand.sql:32` |
| order_cancellation_requests | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260716000000_phase39_orders.sql:156` |
| order_cancellation_requests | order_id | `uuid NOT NULL REFERENCES public.orders(id) ON DELETE CASCADE` | `20260716000000_phase39_orders.sql:156` |
| order_cancellation_requests | actor_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:156` |
| order_cancellation_requests | reason | `text NOT NULL CHECK (char_length(reason) BETWEEN 5 AND 500)` | `20260716000000_phase39_orders.sql:156` |
| order_cancellation_requests | requested_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:156` |
| order_cancellation_requests | resolved_at | `timestamptz` | `20260716000000_phase39_orders.sql:156` |
| order_cancellation_requests | resolved_by | `uuid REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:156` |
| order_cancellation_requests | resolution | `text CHECK (resolution IN ('accepted', 'declined'))` | `20260716000000_phase39_orders.sql:156` |
| order_events | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260716000000_phase39_orders.sql:143` |
| order_events | order_id | `uuid NOT NULL REFERENCES public.orders(id) ON DELETE CASCADE` | `20260716000000_phase39_orders.sql:143` |
| order_events | actor_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:143` |
| order_events | event_type | `text NOT NULL` | `20260716000000_phase39_orders.sql:143` |
| order_events | from_status | `text` | `20260716000000_phase39_orders.sql:143` |
| order_events | to_status | `text` | `20260716000000_phase39_orders.sql:143` |
| order_events | reason | `text` | `20260716000000_phase39_orders.sql:143` |
| order_events | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:143` |
| order_items | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260716000000_phase39_orders.sql:110` |
| order_items | order_id | `uuid NOT NULL REFERENCES public.orders(id) ON DELETE CASCADE` | `20260716000000_phase39_orders.sql:110` |
| order_items | listing_id | `uuid REFERENCES public.listings(id) ON DELETE SET NULL` | `20260716000000_phase39_orders.sql:110` |
| order_items | library_card_id | `uuid REFERENCES public.library_cards(id) ON DELETE SET NULL` | `20260716000000_phase39_orders.sql:110` |
| order_items | quantity | `integer NOT NULL DEFAULT 1 CHECK (quantity > 0)` | `20260716000000_phase39_orders.sql:110` |
| order_items | unit_myr | `numeric(12,2) NOT NULL CHECK (unit_myr > 0)` | `20260716000000_phase39_orders.sql:110` |
| order_items | line_myr | `numeric(12,2) NOT NULL CHECK (line_myr > 0)` | `20260716000000_phase39_orders.sql:110` |
| order_items | multiplier | `numeric NOT NULL` | `20260716000000_phase39_orders.sql:110` |
| order_items | scryfall_id | `uuid NOT NULL` | `20260716000000_phase39_orders.sql:110` |
| order_items | card_name | `text NOT NULL` | `20260716000000_phase39_orders.sql:110` |
| order_items | set_code | `text` | `20260716000000_phase39_orders.sql:110` |
| order_items | set_name | `text` | `20260716000000_phase39_orders.sql:110` |
| order_items | collector_number | `text` | `20260716000000_phase39_orders.sql:110` |
| order_items | foil | `text` | `20260716000000_phase39_orders.sql:110` |
| order_items | condition | `text` | `20260716000000_phase39_orders.sql:110` |
| order_items | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:110` |
| order_items | price_source | `text` | `20260724000000_phase45_auctions_expand.sql:325` |
| order_items | auction_id | `uuid REFERENCES public.auctions(id)` | `20260724000000_phase45_auctions_expand.sql:343` |
| order_items | auction_item_id | `uuid REFERENCES public.auction_items(id)` | `20260724000000_phase45_auctions_expand.sql:352` |
| order_items | finish | `text NOT NULL DEFAULT 'normal'` | `20260724000001_phase45_auctions_rpcs.sql:28` |
| order_no_show_reports | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260716000000_phase39_orders.sql:171` |
| order_no_show_reports | order_id | `uuid NOT NULL REFERENCES public.orders(id) ON DELETE CASCADE` | `20260716000000_phase39_orders.sql:171` |
| order_no_show_reports | reporter_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:171` |
| order_no_show_reports | reported_user_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:171` |
| order_no_show_reports | report_type | `text NOT NULL CHECK (report_type IN ('buyer_unpaid', 'seller_stale_after_payment'))` | `20260716000000_phase39_orders.sql:171` |
| order_no_show_reports | reason | `text NOT NULL CHECK (char_length(reason) BETWEEN 5 AND 500)` | `20260716000000_phase39_orders.sql:171` |
| order_no_show_reports | eligible_at | `timestamptz NOT NULL` | `20260716000000_phase39_orders.sql:171` |
| order_no_show_reports | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:171` |
| orders | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260716000000_phase39_orders.sql:83` |
| orders | buyer_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:83` |
| orders | seller_id | `uuid NOT NULL REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:83` |
| orders | pickup_location_id | `uuid NOT NULL REFERENCES public.pickup_locations(id)` | `20260716000000_phase39_orders.sql:83` |
| orders | status | `text NOT NULL DEFAULT 'awaiting_payment' CHECK (status IN ( 'awaiting_payment', 'preparing_order', 'payment...` | `20260716000000_phase39_orders.sql:83` |
| orders | currency | `text NOT NULL DEFAULT 'MYR' CHECK (currency = 'MYR')` | `20260716000000_phase39_orders.sql:83` |
| orders | total_myr | `numeric(12,2) NOT NULL CHECK (total_myr > 0)` | `20260716000000_phase39_orders.sql:83` |
| orders | preparing_order_at | `timestamptz` | `20260716000000_phase39_orders.sql:83` |
| orders | payment_received_at | `timestamptz` | `20260716000000_phase39_orders.sql:83` |
| orders | dropped_off_at | `timestamptz` | `20260716000000_phase39_orders.sql:83` |
| orders | completed_at | `timestamptz` | `20260716000000_phase39_orders.sql:83` |
| orders | cancelled_at | `timestamptz` | `20260716000000_phase39_orders.sql:83` |
| orders | cancelled_by | `uuid REFERENCES public.profiles(id)` | `20260716000000_phase39_orders.sql:83` |
| orders | cancellation_reason | `text` | `20260716000000_phase39_orders.sql:83` |
| orders | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:83` |
| orders | updated_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:83` |
| pickup_locations | id | `uuid PRIMARY KEY DEFAULT gen_random_uuid()` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | slug | `text NOT NULL UNIQUE` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | name | `text NOT NULL` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | address | `text NOT NULL` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | operating_notes | `text` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | active | `boolean NOT NULL DEFAULT true` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | is_default | `boolean NOT NULL DEFAULT false` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | created_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:39` |
| pickup_locations | updated_at | `timestamptz NOT NULL DEFAULT now()` | `20260716000000_phase39_orders.sql:39` |
| profiles | id | `uuid primary key references auth.users(id) on delete cascade` | `20260101000000_dbb_baseline.sql:25` |
| profiles | username | `text unique not null check (username ~ '^[a-z0-9_]{3,20}$')` | `20260101000000_dbb_baseline.sql:25` |
| profiles | display_name | `text` | `20260101000000_dbb_baseline.sql:25` |
| profiles | deactivated_at | `timestamptz` | `20260101000000_dbb_baseline.sql:25` |
| profiles | created_at | `timestamptz not null default now()` | `20260101000000_dbb_baseline.sql:25` |
| profiles | updated_at | `timestamptz not null default now()` | `20260101000000_dbb_baseline.sql:25` |
| profiles | theme_preference | `text DEFAULT 'system' CHECK (theme_preference IN ('light','dark','system'))` | `20260101000000_dbb_baseline.sql:613` |
| profiles | merchant_bank_name | `text` | `20260716000000_phase39_orders.sql:6` |
| profiles | merchant_account_name | `text` | `20260716000000_phase39_orders.sql:6` |
| profiles | merchant_account_number | `text` | `20260716000000_phase39_orders.sql:6` |
| profiles | merchant_duitnow_id | `text` | `20260716000000_phase39_orders.sql:6` |
| profiles | merchant_payment_instructions | `text` | `20260716000000_phase39_orders.sql:6` |
| profiles | merchant_bank_qr_path | `text` | `20260716000000_phase39_orders.sql:6` |
| profiles | merchant_tng_qr_path | `text` | `20260716000000_phase39_orders.sql:6` |
| profiles | merchant_profile_completed_at | `timestamptz` | `20260716000000_phase39_orders.sql:6` |
## Function signatures (44) and final execute rights
Rights are the result of applying every `GRANT` and `REVOKE` in file order. The model assumes platform default privileges (INFERRED) because the chain explicitly revokes them; the result is that **every one of the 44 functions is executable only by the service role**, which matches `supabase/tests/rpc_execute_privileges.sql` (all private writers and trigger functions revoked from public, anonymous and signed-in roles).

| Function signature | Kind | Last defined at | Final execute rights |
|---|---|---|---|
| `add_auction_draft_item(uuid, uuid, uuid, integer)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:176` | service_role |
| `checkout_auction_buyout(uuid, uuid, uuid, uuid)` | security definer | `20260803000000_phase45c_auction_idempotency_contract.sql:16` | service_role |
| `checkout_auction_claim(uuid, uuid, uuid, uuid)` | security definer | `20260803000000_phase45c_auction_idempotency_contract.sql:93` | service_role |
| `checkout_orders(uuid, uuid, uuid, jsonb)` | security definer | `20260726000000_phase45c_cart_hardening.sql:608` | service_role |
| `checkout_orders(uuid, uuid, uuid, jsonb, text)` | security definer | `20260726000000_phase45c_cart_hardening.sql:362` | service_role |
| `create_auction_draft(uuid, text, integer, text, integer, integer, boolean)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:99` | service_role |
| `delete_card_photo_and_invalidate_export(uuid, uuid)` | security definer | `20260717010000_phase40_expand.sql:182` | service_role |
| `enforce_listing_merchant_profile()` | security definer | `20260716000000_phase39_orders.sql:218` | service_role |
| `extend_auction(uuid, uuid, integer, text)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:440` | service_role |
| `handle_new_profile()` | security definer | `20260101000000_dbb_baseline.sql:62` | service_role |
| `handle_new_user()` | security definer | `20260101000000_dbb_baseline.sql:35` | service_role |
| `import_library_cards(uuid, uuid, jsonb)` | security definer | `20260101000000_dbb_baseline.sql:548` | service_role |
| `invalidate_fb_export_snapshot_on_card_details_change()` | security definer | `20260717010000_phase40_expand.sql:53` | service_role |
| `move_library_cards(uuid, uuid, uuid[])` | security definer | `20261015000000_private_writer_rpc_execute.sql:6` | service_role |
| `phase45_allocate_auction_lines(uuid, integer)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:62` | service_role |
| `phase45c_auction_checkout_fingerprint(text, uuid, uuid, uuid)` | invoker | `20260803000000_phase45c_auction_idempotency_contract.sql:8` | service_role |
| `phase45c_cancel_claim_sale(uuid, uuid)` | security definer | `20260726000000_phase45c_cart_hardening.sql:149` | service_role |
| `phase45c_cart_add(uuid, uuid, integer)` | security definer | `20260726000000_phase45c_cart_hardening.sql:216` | service_role |
| `phase45c_cart_delete(uuid, uuid)` | security definer | `20260726000000_phase45c_cart_hardening.sql:331` | service_role |
| `phase45c_cart_update(uuid, uuid, integer, bigint)` | security definer | `20260726000000_phase45c_cart_hardening.sql:274` | service_role |
| `phase45c_claim_sale_eligible(uuid)` | security definer | `20260726000000_phase45c_cart_hardening.sql:34` | service_role |
| `phase45c_claim_sale_status_sync()` | security definer | `20260726000000_phase45c_cart_hardening.sql:813` | service_role |
| `phase45c_end_claim_sale(uuid, boolean)` | security definer | `20260726000000_phase45c_cart_hardening.sql:120` | service_role |
| `phase45c_expire_claim_sale(uuid)` | security definer | `20260726000000_phase45c_cart_hardening.sql:99` | service_role |
| `phase45c_guard_card_inventory()` | security definer | `20260726000000_phase45c_cart_hardening.sql:890` | service_role |
| `phase45c_listing_card_owned(uuid)` | security definer | `20260726000000_phase45c_cart_hardening.sql:47` | service_role |
| `phase45c_lock_buyer(uuid)` | security definer | `20260726000000_phase45c_cart_hardening.sql:63` | service_role |
| `phase45c_lock_claim_sale_resources(uuid)` | security definer | `20260726000000_phase45c_cart_hardening.sql:72` | service_role |
| `phase45c_reconcile_expired_listings(integer)` | security definer | `20260726000000_phase45c_cart_hardening.sql:178` | service_role |
| `phase45c_sync_listing_reservation()` | security definer | `20260726000000_phase45c_cart_hardening.sql:761` | service_role |
| `place_auction_bid(uuid, uuid, integer)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:311` | service_role |
| `promote_card_photo(uuid, uuid, text)` | security definer | `20260717010000_phase40_expand.sql:81` | service_role |
| `protect_reserved_listing()` | security definer | `20260727000001_phase45c_protect_reserved_listing_identity.sql:32` | service_role |
| `publish_auction(uuid, uuid)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:249` | service_role |
| `relist_auction(uuid, uuid, integer)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:462` | service_role |
| `remove_auction_draft_item(uuid, uuid, uuid)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:212` | service_role |
| `report_order_no_show(uuid, uuid, text, integer, integer)` | security definer | `20260716000000_phase39_orders.sql:487` | service_role |
| `request_order_cancellation(uuid, uuid, text)` | security definer | `20260716000000_phase39_orders.sql:466` | service_role |
| `save_fb_export_snapshot(uuid, uuid, numeric, numeric, numeric, uuid, text, text, text)` | security definer | `20260717010000_phase40_expand.sql:218` | service_role |
| `settle_expired_auctions(integer, timestamptz)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:500` | service_role |
| `transition_order(uuid, uuid, text, text)` | security definer | `20260803000001_phase45c_transition_order_reconciliation.sql:8` | service_role |
| `update_auction_draft(uuid, uuid, text, integer, text, integer, integer, boolean, boolean)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:136` | service_role |
| `update_auction_draft_item(uuid, uuid, uuid, integer)` | security definer | `20260724000001_phase45_auctions_rpcs.sql:227` | service_role |
| `update_library_card_and_invalidate_export(uuid, uuid, jsonb)` | security definer | `20260717010000_phase40_expand.sql:140` | service_role |
## Known gaps
- Types for generated and inherited columns (for example `rarity_rank`) are shown as written (`GENERATED ALWAYS AS ...`); effective query plans and indexes are not listed.
- Indexes are described only where they carry a rule (unique keys); performance indexes are in the migrations.
- Hosted drift (extra columns, missing columns) is UNKNOWN.

## Sources
- `supabase/migrations/20260101000000_dbb_baseline.sql:1-704`
- `supabase/migrations/20260716000000_phase39_orders.sql:1-541`
- `supabase/migrations/20260717010000_phase40_expand.sql:1-281`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:1-475`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:1-585`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:1-908`
- `supabase/migrations/20261015000000_private_writer_rpc_execute.sql:1-54`
- `supabase/tests/rpc_execute_privileges.sql:6-53`
