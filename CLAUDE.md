# CLAUDE.md — DIALED/N

Curated EU fingerboard marketplace. Three interfaces: storefront (consumers), brand partner portal (brands), admin (DIALED/N).
Full brief: `PROMPT_Claude_Code_DIALEDN.md`. Plan: `docs/00_Phase0_Plan.md`. Open values: `docs/OPEN.md`. Out of scope ideas: `docs/LATER.md`.
Order of authority: `docs/02_Decision_Log.md` (newest entry wins) → prompt → build brief → mockup. Report conflicts.

## Working agreement
- Reply to Aiden in **Dutch**. Code, comments, commits and shop text in **English**.
- Work phase by phase (prompt §13). End of each phase: run all tests, commit on a branch `phase-N-<name>`, report briefly (what works, how to check, what is open), then **stop**.
- Tests first for money, shipping, order splitting, refunds, permissions and the fit function.
- Check current official docs before using a framework or payment API. Pin versions.
- Never invent business values: make them settings or marked placeholders (`[€X]`, `[TEST VALUE]`) and list them in `docs/OPEN.md`.
- No features outside scope; suggest them in `docs/LATER.md`.
- No real keys, customer data or payment data in Git. Only `.env.example` is committed.
- Payment test mode only. Never deploy to production or spend money without Aiden's explicit yes.

## Hard rules
1. All brands are treated equally. No exception in code, config or seed data for any brand (including Jalapeño).
2. Visibility is never for sale: no ads, sponsored slots or paid ranking. Default sorting never favours a brand.
3. A brand can never see another brand's data. Enforced on the server and tested.
4. Brands receive only the customer data needed to ship an order.
5. The consumer only deals with DIALED/N. Never expose a brand's email as a contact route.
6. Only branded products. No second-hand, no private sellers.
7. No skill levels for consumers.
8. Always write the name as **DIALED/N**.

## Stack (proposed, pending Aiden's decision in phase 0)
- Backend: Medusa v2 + Mercur core (MIT, never Mercur Enterprise), TypeScript, PostgreSQL, Redis
- Storefront: Next.js App Router, server-rendered — dev port **5501**
- Portal: Mercur vendor panel, restyled — dev port 5502
- Admin: Medusa admin + extensions — `http://localhost:9000/app`
- Payments: `PaymentProvider` interface; Stripe Connect test mode (separate charges and transfers); iDEAL | Wero required
- Email: `EmailProvider` interface; Mailpit locally (`http://localhost:8025`)
- Tests: Vitest (unit/integration), fast-check for money, Playwright (e2e)
- Monorepo: pnpm workspaces — `apps/backend`, `apps/storefront`, `apps/portal`, `packages/domain`, `packages/tokens`, `packages/emails`, `e2e/`

## Commands (to be confirmed in phase 1)
- `docker compose up -d` — Postgres, Redis, Mailpit, MinIO
- `pnpm dev` — all apps
- `pnpm test` / `pnpm test:e2e` / `pnpm typecheck` / `pnpm lint`
- `pnpm seed` — 5 fictional brands (one non-EU)

## Conventions
- Business rules (money, shipping, split, fit, comparison) are pure functions in `packages/domain`, framework-free, fully tested.
- Money: follow Medusa's BigNumber format; never floating point. Convert to minor units only at the payment boundary. All parts must sum exactly to the amount paid (largest-remainder allocation).
- Every vendor endpoint is scoped by the authenticated seller id on the server.
- Webhooks: verify signatures, process idempotently.
- Store applied commission rate and shipping amount on each sub-order.
- Field definitions per category are data, not code.

## Design
- Tokens live in one place: `packages/tokens`. Background `#0E0E0E`, text `#EDEDE8`, panels `#151514`, muted `#8A8A85`, product photo bg `#F4F3EE`. One accent colour from the mockup's set, used sparingly.
- Headings: Archivo, width 62%, weight 900, uppercase, tight line height. Labels/buttons/nav: JetBrains Mono 12px uppercase. Body: Archivo normal width. Fonts self-hosted.
- Square corners, thin lines, max width 1440px. Editorial photos high-contrast B/W, colour on hover; product photos always full colour.
- Photo-led, raw, underground skate/DIY; not a template, not cartoony, no fake tape. Phone first.
- Use the supplied logo files; never redraw the logo.
- Every clickable element has hover, focus-visible and active states. Animate only `transform` and `opacity`; never `transition-all`. Respect `prefers-reduced-motion`.
- Do not build: Learn/Magazine/Events, language or currency switches, reviews/stars, WhatsApp, gift options, favourites, sticker/music features, "Drop 01 · Jalapeño × DIALED/N".
- Visual check: screenshot from localhost (never `file:///`), compare with `design/screenshots/`, at least 2 comparison rounds.

## Quality
WCAG 2.1 AA, good Core Web Vitals on mid-range phones, loading/empty/error states everywhere, SEO (metadata, sitemap, canonical), server-side validation and authorisation on every endpoint, rate limits on login and forms, CI runs typecheck, lint and tests on every PR.
