# Technical FSD — Architecture

**Released version (`main` 34cf0b6).** CONFIRMED source design; live state UNKNOWN.

## Terms used across the technical pages
| Term | Meaning |
|---|---|
| Component | A reusable piece of a screen. |
| Route / API | A server request handler exposing one read or action. |
| RPC | A database function called as one operation. |
| RLS | Row-level security: database rules limiting which rows a session may access. |
| Service role | Server-only privileged database identity; bypasses RLS, so explicit caller checks remain essential. |
| Migration | Versioned SQL that changes schema, functions or permissions. |
| Idempotency | Retrying the same intent returns the earlier outcome instead of writing twice. |
| CONFIRMED / INFERRED / UNKNOWN | Source-inspected / reasoned from source / not established. |

## Components and flow
1. **Screens:** a Next.js 14 app (`nextjs/package.json:5-30`) renders account, collection, marketplace, sale, cart and order screens; React client components handle interaction; Tailwind styles them.
2. **Session:** browser and server clients use the managed auth service; the middleware refreshes cookies on every request and redirects protected prefixes (`nextjs/src/middleware.js:4-66`).
3. **API routes:** each route checks the session when it needs one, then reads rows or calls a guarded database function. Stock-changing writes go through service-only functions.
4. **Database and storage:** a managed Postgres holds profiles, the catalog, collections, offers, carts, orders and audit rows; private storage holds condition photos and merchant QR files; the price cache is a public storage object read by the server.
5. **External data:** the public card API (card image proxy, import enrichment) and the price file built from CardKingdom data.
6. **Browser-only work:** the sale-image generator renders in the browser; only a price and photo-version snapshot is sent back.

## Request pattern in one line
Screen → fetch → route handler → session check → (session client under RLS) or (service client + explicit scoping) → table or function → JSON response.

## Environments and releases
- Local acceptance uses a disposable database and synthetic fixtures.
- `main` and `checkpoint` deploy; other branches do not (`vercel.json:1-17`).
- Release order: implementation, independent review, exact-candidate local UAT, product-owner approval, production action, post-release verification.

## What is not in this version
A camera scanner, a batch add route, an atomic catalog refresh, any auction screen, notifications, shipping, and payment processing are not in the released source.

See [[Home]], [[Tech-Data-Model]], [[Tech-Security-and-Privacy]], [[Tech-Testing-and-CI]].

## Sources
- `nextjs/package.json:5-34`
- `nextjs/src/middleware.js:4-66`
- `nextjs/src/lib/supabaseServer.js:4-23`
- `vercel.json:1-17`
- `.github/workflows/ci.yml:3-53`
