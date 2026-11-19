# Technical FSD — Following and activity

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Follows]].

## Purpose and user-facing behaviour
Signed-in users follow a seller, an active Claim Sale or an active auction. The profile page lists followed Claim Sales, sellers and auctions. Following is a bookmark: it does not reserve stock and no notification sender exists in the released source.

## Components and libraries
- `nextjs/src/components/FollowingSection.js` (profile page list), `ClaimSalesBrowse.js` and `ClaimSaleView.js` (follow toggles for sales), `BazaarDetailModal.js` (follow state for sellers).
- No component follows auctions: no screen calls the auction routes.

## API contracts
#### `GET /api/follows`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `query_modes`:
  - `check`: claim sale id -> {following}
  - `check_user`: seller id -> {following}
  - `check_auction`: auction id -> {following}
  - `ids`: comma list of claim sale ids -> {followed_ids}
  - `auction_ids`: comma list of auction ids (valid UUIDs only; others dropped) -> {followed_auction_ids}
  - `none`: summary of everything the caller follows

**Response**
- `200_check`:
  - `following`: boolean (false on any read failure)
- `200_ids`:
  - `followed_ids`:
    - claim sale ids
- `200_auction_ids`:
  - `followed_auction_ids`:
    - auction ids
- `200_summary`:
  - `claim_sales`:
    - item:
      - `id`: uuid
      - `title`: string
      - `description`: string|null
      - `set_code`: string|null
      - `expires_at`: ISO
      - `status`: string
      - `delivery_option`: string
      - `created_at`: ISO
      - `user_id`: uuid
      - `seller_name`: string|null
  - `users`:
    - item:
      - `id`: uuid
      - `display_name`: string|null
  - `auctions`:
    - item:
      - `id`: uuid
      - `title`: string
      - `seller_id`: uuid
      - `status`: string
      - `starting_bid_myr`: integer
      - `buyout_myr`: integer|null
      - `current_bid_myr`: integer|null
      - `bid_count`: integer
      - `bid_increment`: string
      - `duration_hours`: integer
      - `soft_close_enabled`: boolean
      - `expires_at`: ISO|null
      - `created_at`: ISO
      - `seller_name`: string|null
- `missing_table`:
  - `claim_sales`: []
  - `users`: []
  - `auctions`: []
  - `note`: Follows table not yet migrated

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |

**Effective permissions:** Session user; check modes read under RLS "owner follows crud"; the summary uses the privileged client filtered to the caller follows. Any modes fail soft: errors return false or empty values.

**Depends on:** follows (select; own rows); claim_sales, profiles, auctions (summary joins, privileged)

**Known gaps:**
- Read failures look like an empty follow list (cannot distinguish "follows nothing" from "backend failed").

**Sources:** `nextjs/src/app/api/follows/route.js:24`, `nextjs/src/app/api/follows/route.js:36-137`, `nextjs/src/app/api/follows/route.js:139-255`

#### `POST /api/follows`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `claim_sale_id`: UUID
  - `followee_id`: UUID of a seller
  - `auction_id`: UUID
  - `rule`: exactly one of the three must be present and a UUID

**Response**
- `201`:
  - `following`: True
  - `id`: uuid of the new follow row
- `200_already`:
  - `following`: True
  - `message`: Already following

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Must provide claim_sale_id, auction_id, or followee_id | not exactly one target. |
| 400 | Follow target must be a valid UUID | malformed target. |
| 400 | Cannot follow yourself | followee is the caller. |
| 404 | Claim sale not found | unknown sale. |
| 400 | Cannot follow a <status> claim sale / Cannot follow an expired claim sale | sale not active or past expiry. |
| 404 | Auction not found | unknown auction. |
| 403 | Cannot follow your own auction | caller is the seller. |
| 400 | Cannot follow a <status> auction / Cannot follow an expired auction | auction not active or past expiry. |
| 503 | Auctions are not available yet | auction table or column missing. |
| 503 | Follows table not yet migrated. Please run migration-013. | missing table. |
| 500 | FOLLOW_CREATE_FAILED | other insert failure. |
| 500 | Failed to validate claim sale / Failed to validate auction | validation read failed. |

**Effective permissions:** Session user; the insert runs under RLS "owner follows crud" (follower must be the caller). Target state checks use the privileged client. A database check forces exactly one target per row.

**Depends on:** follows (insert; unique per follower and target; check chk_follows_single_target); claim_sales, auctions (privileged select)

**Known gaps:**
- A followee_id that is not a real profile fails the foreign key and returns FOLLOW_CREATE_FAILED (500).

**Sources:** `nextjs/src/app/api/follows/route.js:260`, `nextjs/src/app/api/follows/route.js:275-296`, `nextjs/src/app/api/follows/route.js:298-349`, `nextjs/src/app/api/follows/route.js:351-376`, `supabase/migrations/20260724000000_phase45_auctions_expand.sql:263-294`, `supabase/migrations/20260101000000_dbb_baseline.sql:641-653`

#### `DELETE /api/follows`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `claim_sale_id`: sale id
  - `auction_id`: auction id
  - `followee_id`: seller id
  - `rule`: at least one; if several are given they are ANDed on the caller own rows

**Response**
- `200`:
  - `success`: True
  - `note`: present only when the table is missing

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Must provide claim_sale_id, auction_id, or followee_id | none given. |
| 500 | FOLLOW_DELETE_FAILED | delete failed. |

**Effective permissions:** Session user; delete under RLS filtered to follower_id = caller.

**Depends on:** follows (delete)

**Known gaps:**
- Deleting a follow that does not exist still returns success.

**Sources:** `nextjs/src/app/api/follows/route.js:381`, `nextjs/src/app/api/follows/route.js:388-416`

## Data, constraints and dependencies
- `follows` (6 columns): follower, followee (seller), claim sale, auction, created time. A check requires exactly one target (`chk_follows_single_target`) and a unique index per follower and target prevents duplicates (`supabase/migrations/20260724000000_phase45_auctions_expand.sql:263-294`).
- Row-level security: owners can read and change their own rows ("owner follows crud"); **any signed-in user can read every follow row** ("authenticated follows select", `auth.role() = 'authenticated'`) (`supabase/migrations/20260101000000_dbb_baseline.sql:651-653`). The application never exposes other people's follows, but a direct table read by a signed-in user is allowed (INFERRED privacy exposure).
- Cancelling a Claim Sale deletes its follows (see [[Tech-Module-Claim-Sales]]).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| No session | 401 | CONFIRMED `nextjs/src/app/api/follows/route.js:29-33` |
| Not exactly one target on create | 400 | CONFIRMED `nextjs/src/app/api/follows/route.js:277-280` |
| Malformed target id | 400 | CONFIRMED `nextjs/src/app/api/follows/route.js:282-284` |
| Follow yourself | 400 | CONFIRMED `nextjs/src/app/api/follows/route.js:287-289` |
| Follow your own auction | 403 | CONFIRMED `nextjs/src/app/api/follows/route.js:340` |
| Ended, cancelled or expired sale or auction | 400 | CONFIRMED `nextjs/src/app/api/follows/route.js:313-317,341-342` |
| Already following | 200 following true | CONFIRMED `nextjs/src/app/api/follows/route.js:362-365` |
| Read failure in a check or the summary | Returns false or an empty list | CONFIRMED (cannot tell "follows nothing" from "backend failed") |
| Delete with several target parameters | All given filters apply together (AND) on the caller's rows | CONFIRMED `nextjs/src/app/api/follows/route.js:398-407` |
| Unfollow something not followed | Success | CONFIRMED |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Followed items on the profile | `app/profile/page.js` → `FollowingSection` | `GET /api/follows` (summary), `DELETE /api/follows` | `follows`, `claim_sales`, `profiles`, `auctions` | `nextjs/scripts/phase45c-test-follows-safe-errors.mjs` |
| Follow or unfollow a sale | `ClaimSalesBrowse`, `ClaimSaleView` | `GET ?ids=` (browse list only; the detail page receives its follow state from the server render), `POST`, `DELETE` | `follows` | same test file and `nextjs/scripts/regression-suite.mjs` |
| Follow a seller | `BazaarDetailModal` | `GET ?check_user=`, `POST`, `DELETE` | `follows` | none found for the seller path |
| Follow an auction | none | `GET ?check_auction=`, `auction_ids=`, `POST`, `DELETE` supported by the route | `follows.auction_id` | none found |

## Test coverage
Presence only (CONFIRMED): `nextjs/scripts/phase45c-test-follows-safe-errors.mjs`, `nextjs/scripts/regression-suite.mjs`.

## Known gaps
- Fail-soft reads hide backend failures behind "not following" or empty lists.
- Seller follows are not checked for existence in the route; a nonexistent seller id fails at the foreign key and returns FOLLOW_CREATE_FAILED.
- Follow rows are readable by all signed-in users at the database level.
- Notification delivery is UNKNOWN (none found in source).

Related: [[Tech-Module-Claim-Sales]], [[Tech-Module-Auctions]], [[Business-Requirements-Support]].

## Sources
- `nextjs/src/app/api/follows/route.js:24`
- `nextjs/src/app/api/follows/route.js:36-137`
- `nextjs/src/app/api/follows/route.js:139-255`
- `nextjs/src/app/api/follows/route.js:260`
- `nextjs/src/app/api/follows/route.js:275-296`
- `nextjs/src/app/api/follows/route.js:298-349`
- `nextjs/src/app/api/follows/route.js:351-376`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:263-294`
- `supabase/migrations/20260101000000_dbb_baseline.sql:641-653`
- `nextjs/src/app/api/follows/route.js:381`
- `nextjs/src/app/api/follows/route.js:388-416`
- `supabase/migrations/20260101000000_dbb_baseline.sql:641-653`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:263-294`
- `nextjs/src/components/FollowingSection.js`
