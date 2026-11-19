# Technical FSD — Accounts and seller eligibility

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected at that revision, not a live-system or test-pass claim. INFERRED = reasoned from source. UNKNOWN = not established. Business view: [[Module-Accounts]].

## Purpose and user-facing behaviour
People register, sign in, recover access and manage their display name and colour theme. Sellers add private payment details (bank, account name, account number or DuitNow identifier, instructions and optional QR images). Completing those details unlocks creating offers; the private collection works without them. Deactivation signs the account out.

## Components and libraries
- Screens: `nextjs/src/app/(auth)/login/page.js`, `nextjs/src/app/(auth)/register/page.js`, `nextjs/src/app/(auth)/reset-password/page.js`, `nextjs/src/app/profile/page.js`.
- Components: `nextjs/src/components/MerchantProfileForm.js`, `nextjs/src/components/FollowingSection.js`, `nextjs/src/components/DBBNav.js`.
- Server pieces: `nextjs/src/middleware.js`, `nextjs/src/lib/supabaseServer.js`, `nextjs/src/lib/supabaseClient.js`, `nextjs/src/lib/merchantProfile.js`.

## API contracts
#### `POST /api/auth/signout`
**Who can call:** public (acts on the caller session if any). **Evidence:** CONFIRMED.

**Request**
- `body`: none read
- `headers`: caller cookies

**Response**
- `success`: HTTP redirect to /login on the request origin after clearing the session
- `body`: none

| Status | Code or message | When |
|---|---|---|
| 500 | unhandled | Auth service failure is not caught; framework default error response. |

**Effective permissions:** No admission guard; signing out an absent session is harmless. No table access.

**Depends on:** Auth service only (signOut).

**Sources:** `nextjs/src/app/api/auth/signout/route.js:5`, `nextjs/src/app/api/auth/signout/route.js:21-22`

#### `GET /api/profile`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none
- `query`: none read

**Response**
- `200`:
  - `email`: string (auth user)
  - `created_at`: ISO string (auth user)
  - `username`: string|null
  - `display_name`: string|null
  - `theme_preference`: "light"|"dark"|"system" (default "system" when unreadable)
  - `profile_created_at`: ISO string|null
  - `stats`:
    - `total_cards`: integer: sum of library quantities
    - `unique_cards`: integer: distinct printings
    - `binder_count`: integer

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |

**Effective permissions:** Session user only; every read runs through the signed-in client under row-level security (own profile, own library, own binders).

**Depends on:** profiles (select, own row); library_cards (select quantity, scryfall_id; own rows); binders (count; own rows)

**Known gaps:**
- Library statistics are read without paging, so collections above the platform row cap (1000 in the local config) are under-counted (INFERRED).

**Sources:** `nextjs/src/app/api/profile/route.js:7`, `nextjs/src/app/api/profile/route.js:14-39`

#### `PATCH /api/profile`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `display_name`: string, optional; trimmed then cut to 60 characters; empty becomes null
  - `theme_preference`: "light"|"dark"|"system", optional
- `invalid_json`: not caught (framework error)

**Response**
- `200`:
  - `success`: True
  - `display_name`: string|null, only if sent
  - `theme_preference`: string, only if sent
- `note`: a body with neither field returns success without any write

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | display_name must be a string | display_name present but not a string. |
| 400 | Invalid theme_preference | value outside light/dark/system. |
| 500 | database message | profile update failed (message returned as-is). |

**Effective permissions:** Session user only; RLS policy "own profile update" limits the write to the caller row. The policy has no column restriction.

**Depends on:** profiles (update display_name, updated_at; update theme_preference)

**Known gaps:**
- The theme update result error is never read, so a failed theme write is still reported as success (CONFIRMED: supabase-js returns the error rather than throwing).
- updated_at is not refreshed when only theme_preference is sent.

**Sources:** `nextjs/src/app/api/profile/route.js:43`, `nextjs/src/app/api/profile/route.js:52-78`, `nextjs/src/app/api/profile/route.js:80-88`

#### `POST /api/profile/deactivate`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `success`: True
- `side_effect`: sets profiles.deactivated_at and updated_at, then signs the caller out

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 500 | database message | privileged update failed. |

**Effective permissions:** Session user only; the write is made with the privileged server key, scoped by the caller id. Deactivation is enforced only by middleware on /library, /binders, /profile, /import, /cart and /api/import.

**Depends on:** profiles (privileged update of deactivated_at, updated_at for the caller)

**Known gaps:**
- Active offers, carts, open orders and auctions are NOT withdrawn or changed by deactivation (CONFIRMED by absence).
- Other API routes do not read deactivated_at (CONFIRMED by search), so a deactivated session can still call them until a protected page is requested.

**Sources:** `nextjs/src/app/api/profile/deactivate/route.js:8`, `nextjs/src/app/api/profile/deactivate/route.js:14-27`, `nextjs/src/middleware.js:27-30`, `nextjs/src/middleware.js:48-63`

#### `GET /api/profile/merchant`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `complete`: boolean
  - `profile`:
    - `bank_name`: string ("" when unset)
    - `account_name`: string
    - `account_number`: string
    - `duitnow_id`: string
    - `payment_instructions`: string
    - `bank_qr_path`: string|null
    - `tng_qr_path`: string|null
    - `bank_qr_url`: string|null signed access valid 300 seconds
    - `tng_qr_url`: string|null signed access valid 300 seconds
    - `completed_at`: ISO string|null

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 503 | MERCHANT_PROFILE_UNAVAILABLE | merchant columns missing (database code 42703). |
| 500 | Could not verify seller payment information | any other profile read error. |

**Effective permissions:** Session user reads only their own profile row (RLS); QR access is signed by the privileged key for the caller own stored paths only.

**Depends on:** profiles (select merchant_* columns; own row); storage bucket merchant-payment-qr (signed read)

**Sources:** `nextjs/src/app/api/profile/merchant/route.js:40`, `nextjs/src/app/api/profile/merchant/route.js:50-69`, `nextjs/src/lib/merchantProfile.js:3-34`

#### `POST /api/profile/merchant`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `kind`: "bank_qr"|"tng_qr", required

**Response**
- `200`:
  - `upload_url`: string, one-time signed upload address
  - `storage_path`: "<caller id>/<kind>.jpg"
  - `kind`: echo of kind

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Invalid QR kind | kind not in the two allowed values. |
| 503 | Merchant QR storage is not configured yet | bucket missing (message match or status 404). |
| 500 | Could not create QR upload URL | any other storage error. |

**Effective permissions:** Session user only; the signed upload address is created with the privileged key for the caller own fixed path.

**Depends on:** storage bucket merchant-payment-qr (create signed upload address)

**Known gaps:**
- Behaviour when an object already exists at the fixed path is UNKNOWN (no overwrite option is passed).

**Sources:** `nextjs/src/app/api/profile/merchant/route.js:124`, `nextjs/src/app/api/profile/merchant/route.js:131-140`, `supabase/migrations/20260716000000_phase39_orders.sql:26-37`

#### `PATCH /api/profile/merchant`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`:
  - `bank_name`: string required, max 80 after trim
  - `account_name`: string required, max 100
  - `account_number`: string, max 80
  - `duitnow_id`: string, max 120 (either account_number or duitnow_id is required)
  - `payment_instructions`: string, max 500
  - `bank_qr_path`: null or exactly "<caller id>/bank_qr.jpg", optional
  - `tng_qr_path`: null or exactly "<caller id>/tng_qr.jpg", optional
- `normalisation`: non-string value is rejected; strings are trimmed, cut to the maximum and empty becomes null

**Response**
- `200`:
  - `success`: True
  - `complete`: True
- `side_effect`: sets merchant_profile_completed_at and updated_at

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Seller payment fields must be strings | any text field has a non-string value. |
| 422 | MERCHANT_PROFILE_INCOMPLETE | bank_name or account_name missing, or neither account_number nor duitnow_id. |
| 400 | Invalid bank_qr storage path / Invalid tng_qr storage path | path is not null and not the caller fixed path. |
| 503 | Seller payment information is not configured yet | database code 42703. |
| 500 | database message | other update failure. |

**Effective permissions:** Session user only; RLS "own profile update". Database CHECK constraints also force the QR path to equal <profile id>/bank_qr.jpg or <profile id>/tng_qr.jpg.

**Depends on:** profiles (update merchant_* columns, merchant_profile_completed_at, updated_at); constraints merchant_bank_qr_owned_path, merchant_tng_qr_owned_path

**Known gaps:**
- The handler does not check that an uploaded QR object exists before storing its path.
- Seller details are self-entered and unverified (assumption A4).

**Sources:** `nextjs/src/app/api/profile/merchant/route.js:75`, `nextjs/src/app/api/profile/merchant/route.js:84-120`, `supabase/migrations/20260716000000_phase39_orders.sql:16-24`

#### `DELETE /api/profile/merchant`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `kind`: "bank_qr"|"tng_qr", required

**Response**
- `200`:
  - `success`: True
- `side_effect`: removes the stored object (errors ignored) and nulls the matching path column

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid QR kind | kind missing or not allowed. |
| 500 | database message | profile update failed. |

**Effective permissions:** Session user only; the object is removed with the privileged key for the caller own fixed path; the column update runs under RLS.

**Depends on:** storage bucket merchant-payment-qr (remove); profiles (update bank/tng QR path to null, updated_at)

**Sources:** `nextjs/src/app/api/profile/merchant/route.js:143`, `nextjs/src/app/api/profile/merchant/route.js:146-156`

#### `GET /auth/callback`
**Who can call:** public (one-time auth code). **Evidence:** CONFIRMED.

**Request**
- `query`:
  - `code`: string, optional; one-time authorization code from the sign-in provider
  - `next`: string, optional; post-login path, default "/library"; NOT validated

**Response**
- `success`: HTTP redirect to the request origin joined with next, with session cookies set
- `failure_or_missing_code`: HTTP redirect to /login with query error=auth_callback_failed
- `body`: none (always a redirect)

| Status | Code or message | When |
|---|---|---|
| 302 | redirect:auth_callback_failed | code missing, or the code exchange returned an error (no JSON error body is ever returned). |

**Effective permissions:** Public entry; anyone holding a valid one-time code obtains a session for that code owner. Session cookies are written by the server client.

**Depends on:** Auth service only (exchangeCodeForSession); no application table is read or written.

**Known gaps:**
- The next value is concatenated onto the origin without checking it starts with a slash; a crafted value could change the redirect host (INFERRED impact, CONFIRMED code).

**Sources:** `nextjs/src/app/auth/callback/route.js:5`, `nextjs/src/app/auth/callback/route.js:8`, `nextjs/src/app/auth/callback/route.js:26-30`

## Data, constraints and dependencies
- `profiles` is one row per sign-in identity (15 columns; see [[Tech-Data-Dictionary]]). Username is unique and must match lower-case letters, digits and underscore, 3 to 20 characters. Theme must be light, dark or system.
- Database triggers create the profile when an account is created and then create a default binder named General (`supabase/migrations/20260101000000_dbb_baseline.sql:35-70`).
- Seller completeness means: completion timestamp present, bank name and account name non-blank, and an account number or a DuitNow identifier non-blank. The same rule is enforced in the API (`nextjs/src/lib/merchantProfile.js:26-31`) and in the database trigger on listings (`supabase/migrations/20260716000000_phase39_orders.sql:218-240`).
- QR image paths are forced to `<profile id>/bank_qr.jpg` or `<profile id>/tng_qr.jpg` by database CHECK constraints (`supabase/migrations/20260716000000_phase39_orders.sql:16-24`). Files live in the private bucket `merchant-payment-qr` (5 MiB, JPEG/PNG/WebP).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Protected screen prefix (`/library`, `/binders`, `/profile`, `/import`, `/cart`, `/api/import`) without a session | Redirect to the login screen | CONFIRMED `nextjs/src/middleware.js:27-38` |
| Signed-in user opens login or register | Redirect to the library | CONFIRMED `nextjs/src/middleware.js:40-46` |
| Deactivated profile requests a protected prefix | Session cleared, redirect to login with a deactivated notice | CONFIRMED `nextjs/src/middleware.js:48-63` |
| Deactivated session calls any other API route | No deactivation check runs | CONFIRMED by search; only the middleware reads `deactivated_at` |
| Seller payment details incomplete | Listing, Claim Sale and Auction creation return 422 (503 if columns missing) | CONFIRMED `nextjs/src/lib/merchantProfile.js:36-44` |
| Another account asks for someone else's payment details | No route returns them except the seller's own profile read and the buyer's own checkout, auction buyout and auction claim responses | CONFIRMED see [[Tech-Module-Cart-Checkout]] |
| Invalid QR kind or path | Rejected before any write | CONFIRMED `nextjs/src/app/api/profile/merchant/route.js:102-111` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Register, sign in, reset password | login, register and reset-password pages use `lib/supabaseClient` | none (browser talks to the auth service); `GET /auth/callback` has no in-app caller (reached by the auth provider redirect) | auth users, then triggers create `profiles` and the default binder | No test file mentions `/auth/callback` (CONFIRMED by search) |
| Sign out | `DBBNav` | `POST /api/auth/signout` | auth session only | No test mentions it |
| Profile summary and theme | `app/profile/page.js` | `GET/PATCH /api/profile` | `profiles`, `library_cards`, `binders` | `nextjs/scripts/regression-suite.mjs` and `nextjs/scripts/perf-baseline.mjs` mention the route |
| Deactivate account | `app/profile/page.js` | `POST /api/profile/deactivate` | `profiles.deactivated_at` | No test mentions it |
| Seller payment details | `MerchantProfileForm` (reached from the profile page) | `GET/PATCH/POST/DELETE /api/profile/merchant` | `profiles`, bucket `merchant-payment-qr` | `nextjs/scripts/phase39-test-checkout-orders.mjs` |
| Route protection | `nextjs/src/middleware.js` (every request) | all | `profiles.deactivated_at` | none found |

## Test coverage
Test presence is CONFIRMED, not execution: `nextjs/scripts/phase39-test-checkout-orders.mjs`, `nextjs/scripts/regression-suite.mjs`. No test was found for sign-out, deactivation, the auth callback or the middleware redirects.

## Known gaps
- Deactivation is enforced only by the middleware on six prefixes; it does not withdraw offers or block other API routes (CONFIRMED). Whether a deactivated user can reverse it by updating their own profile row is INFERRED: the policy "own profile update" has no column limit and no column privilege is revoked in the chain.
- The sign-in callback concatenates the optional `next` value onto the origin without checking it (CONFIRMED code, INFERRED impact).
- Platform-level auth settings (providers, email templates, password rules) are UNKNOWN.

Related: [[Tech-API-Reference]], [[Tech-Permissions-Matrix]], [[Business-Requirements-Breakdown]].

## Sources
- `nextjs/src/app/api/auth/signout/route.js:5`
- `nextjs/src/app/api/auth/signout/route.js:21-22`
- `nextjs/src/app/api/profile/route.js:7`
- `nextjs/src/app/api/profile/route.js:14-39`
- `nextjs/src/app/api/profile/route.js:43`
- `nextjs/src/app/api/profile/route.js:52-78`
- `nextjs/src/app/api/profile/route.js:80-88`
- `nextjs/src/app/api/profile/deactivate/route.js:8`
- `nextjs/src/app/api/profile/deactivate/route.js:14-27`
- `nextjs/src/middleware.js:27-30`
- `nextjs/src/middleware.js:48-63`
- `nextjs/src/app/api/profile/merchant/route.js:40`
- `nextjs/src/app/api/profile/merchant/route.js:50-69`
- `nextjs/src/lib/merchantProfile.js:3-34`
- `nextjs/src/app/api/profile/merchant/route.js:124`
- `nextjs/src/app/api/profile/merchant/route.js:131-140`
- `supabase/migrations/20260716000000_phase39_orders.sql:26-37`
- `nextjs/src/app/api/profile/merchant/route.js:75`
- `nextjs/src/app/api/profile/merchant/route.js:84-120`
- `supabase/migrations/20260716000000_phase39_orders.sql:16-24`
- `nextjs/src/app/api/profile/merchant/route.js:143`
- `nextjs/src/app/api/profile/merchant/route.js:146-156`
- `nextjs/src/app/auth/callback/route.js:5`
- `nextjs/src/app/auth/callback/route.js:8`
- `nextjs/src/app/auth/callback/route.js:26-30`
- `nextjs/src/middleware.js:24-63`
- `nextjs/src/lib/merchantProfile.js:3-44`
- `supabase/migrations/20260101000000_dbb_baseline.sql:25-70`
- `supabase/migrations/20260716000000_phase39_orders.sql:6-37`
- `nextjs/src/app/profile/page.js:80`
