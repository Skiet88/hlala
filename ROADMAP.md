# Hlala roadmap

The plan from the current state to launch. CLAUDE.md has the context; this file
has the order of work.

## How to use this file (for Claude)

1. At the start of a session, find the first phase whose status is not DONE.
   That is the current phase. If the owner asks for something else, do that,
   but say which phase it belongs to.
2. Before building anything in a phase, give the owner a short plan for it and
   wait for him to say go (his standing rule). Then finish it fully.
3. Items marked **OWNER DECISION** are his to make. Present the options with a
   recommendation and stop; never pick for him.
4. At the end of every session: tick finished items, set phase status, add new
   decisions or discovered work to the right phase, update the "Last updated"
   line, then commit and push as the owner (see CLAUDE.md).
5. If work reveals the order below is wrong, say so and propose the change. Do
   not silently reorder.

Last updated: 2026-12-01. Backend live on Render against Supabase. Frontend
live on Vercel (https://hlala.vercel.app), genuinely connected to the
real backend (CORS added), checked end to end from a real network.

## Why this order

Make it build before changing it. Put a real database and migrations in place
before any real data exists. Real sign in before anyone outside can touch it.
File storage before checks, because the trust badge depends on photos. Payments
come late because they carry the most risk and need business decisions first.
The frontend can start once sign in exists, in parallel with phases 3 to 5.

---

## Phase 0: Make it build — status: DONE

- [x] `cd backend && mvn test` passes. All 40 tests passed on the first build;
      no wiring or mapping fixes were needed.
- [x] App starts with `mvn spring-boot:run`; seeded admin ids print in the log.
      Excluded `UserDetailsServiceAutoConfiguration` so Spring no longer creates
      an unused in memory user and prints its password at startup.
- [x] Walk the journey by hand once: list, publish, check, apply, accept, start
      tenancy, pay, move in, rent, handover, two admin release, audit trail, plus
      the refusals (tenant approving, same admin twice, no header).
- [x] GitHub Actions workflow running `mvn test` on every push and PR
      (`.github/workflows/backend-ci.yml`, JDK 17).
- [x] Open a PR from `feature/backend-spring-boot` to `main`; owner merges (PR #2, merged 2026-11-23).

Done when: tests are green locally and in CI, and the branch is merged.

## Phase 1: Real database — status: IN REVIEW (confirming the live Render + Supabase deploy)

- [x] Flyway migrations for the current schema; every profile now runs
      `ddl-auto=validate`. V1 baseline (foreign keys, uniqueness and CHECK rules),
      V2 indexes, V3 version columns.
- [x] No local database: the owner uses Supabase and runs nothing locally.
      Tests run in CI on a Testcontainers Postgres. No test needed H2, so it is
      gone. (A docker-compose file was added and then removed in this phase.)
- [x] Indexes for every repository lookup, not only the three hot ones.
- [x] Found in this phase: two admins approving at the same moment could leave
      a deposit stuck. Fixed with optimistic locking in its own commit, so the
      owner can drop it if he prefers (he said continue on the plan); a test
      reproduces the race.
- [x] **OWNER DECISION, database:** Supabase Postgres.
- [x] Row level security on every table (V4) so Supabase's Data API cannot
      reach the data; a test enforces it for future tables.
- [x] **OWNER DECISION:** where the app itself is hosted: Render (free web
      service `hlala`, Oregon, Docker runtime, building `backend/Dockerfile`
      from `main`).
- [x] `backend/Dockerfile` added (multi-stage: Maven/JDK to build, a slim JRE
      to run, non-root user). `server.port` reads Render's `PORT`;
      `DB_POOL_SIZE` (default 5) keeps the Hikari pool inside what Supabase's
      free pooler shares across connections.
- [x] **Found in this phase, pulled forward from Phase 2:** `application.yml`
      defaulted to the `local` profile, which turns on the `X-Dev-User-Id` dev
      login; a deploy that forgot to set `SPRING_PROFILES_ACTIVE` would have
      been open to anyone. Fixed: no default profile, so with none set there
      is also no datasource and the app refuses to start rather than run
      insecurely. Verified by hand: no profile + no database fails fast; the
      `prod` profile against a real Postgres applies all 4 migrations, serves
      `/listings`, and returns 401 for the dev header.
- [x] Point the app at the Supabase project and confirm V1 to V4 apply there
      on the live deploy. Confirmed: all 30 tables exist in the `hlala`
      Supabase project, every one with row level security on, checked both
      via Render's logs and by querying Supabase directly.
- [x] **Found deploying to Supabase:** a fresh Supabase project is not an
      empty schema. Its "enable row level security automatically" setting
      installs a small helper object (`rls_auto_enable`) in `public` before
      any migration runs, and Flyway refuses to migrate a non-empty schema
      with no history table. First deploy attempt failed with
      "Found non-empty schema(s)". Fixed with `spring.flyway.baseline-on-migrate:
      true` and, importantly, `baseline-version: "0"` rather than Flyway's own
      default of 1, so nothing is skipped: every real migration still runs in
      full. Verified against a throwaway Postgres carrying the same kind of
      pre-existing object: baselines at 0, then applies V1 to V4 in full, all
      30 tables created with row level security on. CI's genuinely empty
      Testcontainers schema is unaffected; the setting only matters when the
      schema is non-empty.
- [ ] Confirm the Data API is off in the Supabase dashboard.
- [ ] Match the Testcontainers Postgres version (16) to the project's version
      (17), now that the live deploy confirms Supabase runs Postgres 17.

Done when: the app runs on Postgres from migrations alone, deployed on Render
against Supabase, and that has been checked against the live service. All of
this is now true, except the two smaller housekeeping items above.

## Phase 2: Real sign in — status: TODO

- [ ] Phone number plus one time PIN by SMS, behind an `OtpSender` interface.
- [ ] Short lived access tokens plus refresh tokens; replace the dev header in
      every profile except `local`.
- [ ] Rate limit OTP requests and attempts per phone and per IP; lock after
      repeated failures. SIM swap fraud is real here, so treat this as security work.
- [ ] Mark `User.phoneVerified` on success.
- [x] ~~`application.yml` sets `spring.profiles.active: local` as the default~~
      Done in Phase 1, pulled forward because it blocked deploying safely: no
      default profile now; with none set there is no datasource either, so the
      app fails to start instead of running with the dev header open.
- [ ] Replace the dev header entirely with real sign in (this phase's own work
      below); the fix above only stopped it being the silent default.
- [ ] Clients must handle 409 "try again" on writes (optimistic locking). Note
      for the frontend in Phase 7 as well.
- [ ] **OWNER DECISION:** SMS provider (cost per message matters at this scale).

Done when: no protected endpoint can be reached without a verified phone, and
the dev header is impossible outside `local`.

## Phase 3: Files and the checker workflow — status: TODO

- [ ] Object storage behind a `FileStore` interface (S3 compatible); uploads via
      short lived signed URLs; size and type limits.
- [ ] Room photos, checker photos, voice notes, dispute evidence all go through it.
- [ ] Checker photos must be taken in the app: record capture time and location
      server side and reject gallery uploads, so a checker cannot fake a visit.
- [ ] Strip location data from photos shown publicly.
- [ ] Checker job assignment (today checkers only see a queue).
- [ ] **OWNER DECISION:** how checkers are paid; this is the `[PAY PER CHECK]`
      placeholder. Do not invent a number.

Done when: a listing can be verified end to end with real photos.

## Phase 4: Finish the tenancy rules — status: TODO

Gaps known from the planning chat:
- [ ] **Split settlements need amounts.** `RESOLVED_SPLIT` / `PARTIALLY_SETTLED`
      records no amounts yet. The MoveOut screen shows itemised deductions (for
      example R350 for a window) that the tenant accepts or disputes. Model the
      deductions, and make the split carry the landlord and tenant amounts,
      which must add up to the hold.
- [ ] **Verification ticks have no flow.** Nothing sets `idVerified`,
      `incomeVerified` or `referencesChecked`. Build the verification step;
      keep the rule that landlords see ticks only, never documents.
- [ ] Move-in and move-out condition photos (the MoveIn and MoveOut screens).
- [ ] Lease signing details: a plain English and isiXhosa document and the audio
      "listen" option from the Lease screen.
- [ ] Wanted board (tenants post what they need; landlords respond).
- [ ] Viewing reschedule, cancel and no-show.

Done when: every screen in the prototype has the backend it needs, except
chat and payments.

## Phase 5: Notifications and chat — status: TODO

- [ ] Delivery channels behind the existing `NotificationService`: in app, SMS
      fallback (the Saved screen promises SMS alerts).
- [ ] Saved search alerts.
- [ ] In app chat between tenant and landlord, with `FraudSignalScorer` run on
      messages and the scam warning banner from the Chat screen.
- [ ] Replace the keyword fraud scorer with a better one, still behind the interface.
- [ ] **OWNER DECISION:** whether to use WhatsApp as a channel.

## Phase 6: Payments — status: TODO

- [ ] `PaymentGateway` interface; webhook replaces the admin
      `payment-confirmed` endpoint. Verify webhook signatures and make every
      handler idempotent; payment code must survive duplicate and replayed events.
- [ ] Payout to the landlord or refund to the tenant after a terminal hold
      state, recorded against the hold's audit log.
- [ ] Cash at a till, EFT, card, and "pay in two parts", as on the Pay screen.
- [ ] Reconciliation report for admins.
- [ ] **OWNER DECISION:** payment provider.
- [ ] **OWNER DECISION:** the platform fee; this is the `[YOUR FEE]` placeholder.
- [ ] **OWNER DECISION, get advice:** holding other people's deposits may need a
      licensed partner (for example a bank escrow or trust account). Raise this
      before going live with real money; do not assume either way.

## Phase 7: Frontend — status: IN PROGRESS (live on Vercel, connected for real to the live backend)

The owner chose to build the frontend now, before Phase 2, and to run it
against the real backend from the start rather than the mock, even though most
screens still only show the public listing data Phase 1 serves. It is merged
into `main` alongside the backend.

- [x] **OWNER DECISION:** technology: a PWA (React, TypeScript, Vite).
- [x] **OWNER DECISION:** screens run on a mock API behind an `ApiClient`
      interface until real sign in exists.
- [x] **OWNER DECISION:** English only for now. isiXhosa later, written by a
      fluent speaker, not machine translated.
- [x] All 30 prototype screens built, same palette and fonts (fonts self hosted,
      no Google calls), plus a screen index at `/screens` for review.
- [x] Light for low end phones: no map or UI library, screens outside the
      tenant's first visit load on demand, hand written service worker keeps
      the app shell working on weak signal and never caches API data.
- [x] Admin back office as a wide web layout (`/admin`).
- [x] Tests: business rules, both API clients, user flows, every route (79).
      Frontend CI runs audit, type check, tests and build.
- [x] **OWNER DECISION:** hosting: Vercel (its own project, not Render; the
      backend stays on Render). `frontend/vercel.json` rewrites every path to
      `index.html` so client side routes survive a refresh.
- [x] **OWNER DECISION:** run against the real backend (`VITE_API_MODE=http`,
      `VITE_API_BASE_URL=https://hlala.onrender.com`), not the mock, so public
      listing browsing is genuinely live. Every other screen still shows the
      honest "needs sign in" message until Phase 2, rather than pretending.
- [x] CORS added on the backend (`CORS_ALLOWED_ORIGINS`) so the browser is
      actually allowed to call it from the Vercel domain; empty by default
      everywhere else, so nothing is silently opened up.
- [x] Live at https://hlala.vercel.app, deploying from `main`.
      Checked for real, not simulated: from a real network, the live backend's
      preflight and GET both return a matching
      `Access-Control-Allow-Origin: https://hlala.vercel.app`, and the
      frontend site itself answers 200.
- [ ] Switch the rest of the screens to the real API as each backend call
      lands (Phase 2 on).
- [ ] Backend gaps the screens need: richer listing summaries (today the client
      loads each listing in full), walking times and map positions, landlord
      display names, chat, wanted posts, saved searches and alerts,
      notifications feed, move out deductions (Phase 4), payments (Phase 6).
- [ ] Real map and walking routes (needs a map provider decision).
- [ ] In app camera capture for checker and listing photos (Phase 3).
- [ ] isiXhosa, once a fluent translator is available.

## Phase 8: Launch readiness — status: TODO

- [ ] POPIA: consent, data export and deletion requests (the Admin screen has a
      privacy requests section), retention rules.
- [ ] Security review: authorisation tests for every endpoint, dependency
      scanning, secrets management, a penetration test pass.
- [ ] Logging, metrics and alerts; backups with a tested restore.
- [ ] Deploy pipeline and a staging environment.
- [ ] Small pilot in one area before a wider launch.
