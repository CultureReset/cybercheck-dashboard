# cybercheck-dashboard

**What it is:** a CyberCheck monorepo with four parts:
- the February 2026 vanilla-JS business dashboard
- its Express + Supabase backend
- the Circle Boats rental site
- **Profile OS**, added in October 2026: a Next.js 16 app where a business installs app modules and publishes them as blocks on its public page

**What it does:** the old dashboard and backend give businesses bookings, inventory, menu, reviews and similar tools on one Supabase project. Profile OS serves public profile pages at `/:slug` and an authenticated studio at `/dashboard` from an isolated `profile_os` Postgres schema with RLS.

**Status:**
- The dashboard, backend and site are an older snapshot (2026-02-28).
- Profile OS is partial but real work: 10 commits on 2026-10-28, with a follow-up on unmerged branch `fix/profile-os-polish`.
- Since then, only README commits.

## Where it fits

This is the CyberCheck / GCR owner-surface line. Profile OS is the newest design here for owner public pages (artists, restaurants, venues, realtors, charters, shops). It overlaps in purpose with the VAPPS Store / Studio idea in A NEXT GENT, where installable apps render onto a profile. It optionally sends leads to n8n (`N8N_PROFILE_LEAD_WEBHOOK_URL`).

The current production dashboard and API are elsewhere: `Dashboards-users-` and `gcr-api-clean`. The three older folders are near-copies of `cybercheck-backend` (see Gaps).

## How it works

### Profile OS (`profile-os/`)

1. **Schema.** `supabase/migrations/0001`–`0006` create the `profile_os` schema with 34 tables:
   - organizations, organization_members, modules, module_versions
   - profiles, profile_domains, profile_modules, profile_blocks, profile_actions
   - catalog, menu_items, specials, events, forms, contacts, leads, reviews, bookings, products, orders
   - live_sessions and votes, qr_codes, sms_opt_ins, analytics_events, audit_log

   They also create the functions `profile_os.is_org_member` and `public.cc_get_profile_payload`. RLS is on every table, and `0002` seeds three demo profiles: `tide-table-demo`, `wave-room-demo` and `coast-key-demo`.
2. **Public page.** `src/app/[slug]/page.tsx` loads a profile through `src/lib/profile.ts`. That calls `cc_get_profile_payload` server-side with the service-role key, so the browser never touches tables. `profile-renderer.tsx` then draws blocks in `profile_blocks` order.
3. **Public APIs:**
   - `/api/public/[slug]` returns the payload.
   - `/api/public/[slug]/actions` records actions.
   - `/api/public/[slug]/forms` accepts lead forms (`public-lead-form.tsx`).
4. **Studio.** Supabase Auth runs through `@supabase/ssr` (`src/proxy.ts` refreshes the session, and there are `/login`, `/auth/confirm` and `/auth/signout`). The studio routes are:
   - `/api/studio`, `/api/studio/onboard` and `/api/studio/apps`
   - `/api/studio/profiles/[profileId]` with `blocks`, `blocks/[blockId]`, `modules` and `content`

   The UI components are `module-studio.tsx`, `content-manager.tsx` and `app-builder.tsx` (versioned app packages, `0006`). `src/lib/studio.ts` checks organization membership before writes.
5. **Modules.** `src/lib/modules.ts` defines 18 module keys: quick_actions, catalog, menu, specials, events, booking, shop, reviews, lead_forms, gallery, sms_opt_in, analytics, live_session, tips, content_wall, loyalty, ai_media and team. Each has a category and a default block. `0004` makes the catalog manifest-driven, and `0005` adds goal-based recommendations.

### Older dashboard / backend / site

These are the same design as `cybercheck-backend`:
- **API.** Express API on `PORT` 3000. It mounts `/api/auth`, `/api/dashboard`, `/api/public` (domain-resolved), `/api/admin`, `/api/gcr`, `/api/stripe`, `/api/analytics` and `/api/webhooks`, and serves the dashboard and site as static folders.
- **Dashboard.** It logs in with Supabase Auth and reads data under RLS by `site_id`.
- **Site.** The Beachside Circle Boats pages.

## What's inside

| Path | Files | Contents |
|---|---|---|
| `profile-os/` | 47 | Next.js 16 / React 19 / TypeScript app: `src/app/` (pages and API routes), `src/components/` (5), `src/lib/` (modules, profile, studio, Supabase clients), `supabase/migrations/` (6), `.env.example`. A committed `tsconfig.tsbuildinfo` (build artifact). |
| `cybercheck-backend-api/` | 26 | Express API: `server.js`, `db.js`, `routes/` (9), `middleware/`, `utils/sms.js`, `schema*.sql` and `supabase/01–06*.sql`. |
| `cybercheck-dashboard-platform/` | 52 | Vanilla-JS dashboard: `index.html`, `login.html`, `config.js`, `shared-data.js`, `js/` (about 33 modules), `tabs/`, `css/`. |
| `circle-boats-website/` | 24 | Circle Boats site: HTML pages, `tracking.js`, images. |
| `README.md` | | This file. |

## Run / deploy

```bash
# Profile OS
cd profile-os
cp .env.example .env.local     # fill in the values below
npm install
npm run dev                    # also: npm run build, npm start, npm run typecheck
# open /tide-table-demo, /wave-room-demo, /coast-key-demo, /dashboard
# apply supabase/migrations/0001..0006 to the Supabase project first

# Old API
cd cybercheck-backend-api && npm install && npm run dev   # :3000
```

**Profile OS env var names:** `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (server only), `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `N8N_PROFILE_LEAD_WEBHOOK_URL` (optional).

**Old API env var names:** `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `JWT_SECRET`, `PORT`, `NODE_ENV`, `CORS_ORIGINS`, `STRIPE_*`, `PLATFORM_FEE_PERCENT`, `TWILIO_*`.

There is no deploy config in this repo; the `vercel.json` files present in `cybercheck-backend` are absent here. There are no tests. `typecheck` was not run here.

## Last month

- **2026-11-11** `5dfbdd0` and `68553da`: README commits (docs only).
- The last code commits are the Profile OS series on **2026-10-28**:
  - Foundation, then the modular marketplace and dynamic blocks.
  - The authenticated studio and public interaction APIs.
  - Content managers, goal-based recommendations, and versioned app packages with the App Builder.
  - The manifest-driven catalog and renderer, then fixes for styling, public interactions, delete support and public renderers.

Other branches:
- `fix/profile-os-polish` (2026-10-28, not merged): UX polish, a `0007_profile_os_role_split_rls.sql` RLS role split and public rate limits. 24 files changed.
- `docs/readme-accuracy-2026-11-02`: README updates.
- `master` (2026-03-02): the older dashboard with domain settings.
- `claude/repo-code-analysis-y4n1k7`: README.

## Gaps and risks

- **Profile OS is not finished.**
  - The RLS role split and the rate limits are only on `fix/profile-os-polish`.
  - The README's own next steps are not done: Stripe Connect checkout and webhooks, booking normalization, and realtime live voting.
  - Several module keys (tips, ai_media, content_wall, loyalty) only exist in the registry.
- **Duplication.**
  - `cybercheck-backend-api/`, `cybercheck-dashboard-platform/` and `circle-boats-website/` are near-copies of the folders in `cybercheck-backend`, with differences in `server.js`, `routes/auth.js`, `js/auth.js`, `js/cc.js`, `js/profile.js`, `login.html` and `index.html`.
  - That repo also has `07-fix-signup-rls.sql`, `vercel.json` and `.env.example`, which this one lacks.
  - The site is a third copy of `circle-boats-main-`.
- **Committed key.** A Supabase **anon** JWT is in `cybercheck-dashboard-platform/js/supabase-client.js`. That is public by design, but it is tied to a live project. No service keys are committed; Profile OS keeps the service-role key server-side by design.
- `profile-os/tsconfig.tsbuildinfo` is a committed build artifact.
