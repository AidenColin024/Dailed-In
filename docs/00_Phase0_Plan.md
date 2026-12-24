# DIALED/N — Phase 0: Plan

Status: proposal, waiting for Aiden's decision. Date: 2026-12-24.

## 0. Sources read

| Source | Status |
|---|---|
| `PROMPT_Claude_Code_DIALEDN.md` | Read. Main source for this plan. |
| `docs/02_Decision_Log.md` | **Missing** |
| `docs/05_Bouwbrief_Launch_1.0.md` | **Missing** |
| `docs/04_Brief_Aiden_Productgegevens_en_filters.md` | **Missing** |
| `design/Launch_mockup.html`, `design/screenshots/` | **Missing**, so the accent colour set cannot be read yet |
| Logo files / `brand_assets/` | **Missing** |
| Previous `CLAUDE.md` (generic frontend template) | Read, archived in `docs/archive/`; it conflicts with the prompt (see §8) |

## 1. Stack verification

Checked against current public sources (December 2026). Versions are re-checked against the official docs at the start of phase 1.

- **Medusa**: v2 line, currently 2.25.x. MIT. Releases are frequent and sometimes contain breaking changes, so pin exact versions.
- **Mercur**: core is MIT, latest release v2.4.0 on Medusa 2.22 (requires Node 22.22+). It is open core: "Mercur Enterprise" (ledger, reconciliation, Buy Box, connectors) is commercial, and **we will not use it**. The project is young and has one dominant maintainer.
- **Stripe**: iDEAL | Wero is supported, including on Connect, with full and partial refunds within 180 days.
- **Mollie**: Connect split payments exist ("routing"). They must be enabled on request, the platform owns the payment, and partial refunds need explicit `routingReversals`.

### Requirement comparison

| Requirement | Mercur 2.4 (on Medusa) | Plain Medusa v2 + own marketplace module |
|---|---|---|
| Seller (brand) model, seller auth actor | Out of the box | Build (Medusa has a documented marketplace recipe) |
| Separate brand portal with its own login | Out of the box (vendor panel app), restyle and trim | Build a full app |
| Multi-seller cart, one checkout | Out of the box | Medusa cart supports this; grouping logic must be built |
| Split order per brand | Out of the box: cart completion creates one order per seller under an "order group" | Build (custom complete-cart workflow) |
| Commission per sub-order, rate stored | Commission module, replaceable | Build |
| Payouts via Stripe Connect | `@mercurjs/stripe-connector-plugin`: payout per seller order, reversal per refund | Build (transfers, reversals, scheduled jobs) |
| Partial refund of one sub-order | Medusa refunds + payout reversal per order; **verify** that it touches only the one sub-order | Build |
| Per-brand route shipping table + threshold | **Build** (our own module) | Build |
| Fit function, set-up mode, brand-shop blocks, spotlight, questions inbox, signals, comparison | **Build** | Build |
| Admin 2FA | Medusa 2.25 has MFA for admin users. **Verify** that it covers the Mercur admin | Same |
| Features we must switch off | Offers / multi-seller per product, master products, Buy Box, AI agents, reviews | None |

### What it costs to run (estimate, test and launch scale)

Both options have the same running costs. Only the build effort differs.
- App hosting (backend, worker, storefront, portal): about €40–120 per month on an EU PaaS
- Managed PostgreSQL with point-in-time restore: about €20–50 per month
- Managed Redis: about €10–30 per month
- Object storage plus CDN for images: about €5–20 per month
- Transactional email: about €0–20 per month at launch volume
- Stripe: per-transaction fees plus Connect fees per active account. Check the current price list before choosing between Stripe and Mollie.
- No licence fees: everything is MIT, and Mercur Enterprise is excluded.

### Recommendation

**Mercur 2.4 core (MIT) on Medusa 2.22, with the versions pinned.** It provides the hardest marketplace parts out of the box: seller auth, a separate vendor portal, split orders, commission and payouts. Building those ourselves would take weeks and add risk. We restyle the vendor panel and switch off the parts we do not use. Everything specific to DIALED/N goes into our own Medusa modules, so we are not tied to Mercur internals.

Risks of this choice, and how we limit them:
1. **Young project with one main maintainer.** We pin versions and keep our logic in our own modules. If Mercur stalls, we fork the MIT code.
2. **Mercur lags Medusa** (2.22 vs 2.25). Security fixes arrive later. We track releases and decide on each upgrade.
3. **Capture timing.** Mercur's Stripe plugin authorises once and captures later. iDEAL | Wero is captured immediately, so it has no separate authorise step. **This is the first thing to verify in phase 1.** If it does not fit, we write our own payment-flow adapter behind the provider interface.

Fallback if the phase 1 spike fails: plain Medusa v2 plus our own marketplace module, reusing Mercur's MIT code as reference.

## 2. Architecture

```
                    ┌──────────────────────────┐
 Consumer ─────────▶│ storefront (Next.js App   │  :5501 in dev
                    │ Router, SSR, own fonts)   │
                    └────────────┬─────────────┘
                                 │ Store API (publishable key)
 Brand ────▶ portal (Mercur vendor panel, restyled)  :5502 in dev
                                 │ Vendor API (seller auth actor)
 DIALED/N ──▶ admin (Medusa admin + DIALED/N extensions)  :9000/app
                                 │ Admin API (user actor + roles)
                    ┌────────────▼─────────────┐
                    │ backend: Medusa 2 + Mercur│  :9000
                    │ + DIALED/N modules        │
                    │ worker (jobs, webhooks)   │
                    └──┬──────────┬──────────┬──┘
                  PostgreSQL    Redis     S3 storage
                       │
       providers behind interfaces: PaymentProvider (Stripe | Mollie),
       EmailProvider (Postmark/Resend | Mailpit in dev), Analytics (consent-aware)
```

Repo layout (monorepo, pnpm workspaces; the exact scaffold follows the current Mercur docs):
```
apps/backend      Medusa + Mercur + src/modules/* (our modules)
apps/storefront   Next.js
apps/portal       vendor panel (restyled)
packages/tokens   design tokens (one source, exported as CSS variables + TS)
packages/domain   pure TS: money, shipping, split, fit, comparison (unit-tested, no framework)
packages/emails   email templates (React Email or similar)
e2e/              Playwright
docs/             plan, OPEN, LATER
```

Key principle: **all business rules that involve money, shipping, splitting, fit and comparison live in `packages/domain` as pure functions with tests.** The Medusa workflows call them.

### Payment model
One payment for the whole order. Stripe calls this "separate charges and transfers": DIALED/N's platform account charges the consumer, and after the order is fulfilled or captured, Stripe transfers money to each brand's connected account (the brand's sub-order total minus commission, plus shipping). It is the only Stripe Connect model that splits one charge across several brands. As a result, DIALED/N is the settlement merchant, and that matches "the consumer only deals with DIALED/N". The tax and legal implications are OPEN (accountant).

### Money
Medusa v2 stores amounts as `BigNumber`, in major units with a raw precision value. We follow that in all modules and do arithmetic with Medusa's `MathBN` or our own integer-cent helpers in `packages/domain`. Floats are never used. We convert to integer minor units only at the payment-provider boundary. Splits use largest-remainder allocation, so the parts always add up to the total exactly. A property-based test checks this.

## 3. Data model (own additions on top of Medusa + Mercur)

Medusa/Mercur already provide: Product, ProductVariant, ProductCategory, Inventory (items, levels, reservations), Cart, Order, OrderGroup (Mercur), Payment, Refund, Customer, Seller, SellerMember, Commission, Payout.

Our own modules (names provisional):

**catalog-attributes**
- `AttributeDefinition`: category_id, key, label, type (enum | int | decimal | bool), unit (mm, g, …), required, min, max, allowed_values[], help_text, level (product | variant), filterable, sort. The field definitions are data, so new fields need no rebuild.
- `AttributeValue`: owner_type (product | variant), owner_id, definition_id, value_enum | value_num | value_bool. Indexed per category for filtering.

**shipping-routes**
- `ShippingZone`: code (EU, UK, NA, ASIA, …), countries[]
- `ShippingRoute`: from_zone_id, to_country, amount (BigNumber), currency. A missing row means checkout is blocked.
- Seller extension: ships_from_country, ships_from_zone_id, delivery_days_min/max, is_non_eu (derived)
- Settings: free_shipping_threshold (one value for all brands)

**marketplace-settings** (versioned key/value with audit): commission_rate, fit_tolerance_mm, signal thresholds, max_response_hours, comparison_min_group (5). Every sub-order stores `commission_rate_applied` and `shipping_amount_applied`.

**consents**
- `OrderConsent`: order_id, type (non_eu_shipping | withdrawal_ack | …), text, text_version, accepted_at
- `CookieConsent`: anonymous id, choices, version, timestamp (only if we need to prove consent)

**brand-shop**
- `BrandShopVersion`: seller_id, status (draft | in_review | live | rejected), blocks JSON (typed: header, text ≤80 words, maker_story, products, seller_details, gallery, video, featured), submitted_at, reviewed_by. There is exactly one live version, and it stays live while a draft is in review.

**content** (portable to Magazine/Learn later): `ContentEntry` with type (guide | maker_story | legal | info), slug, title, body blocks, status, and `filter_query` for guide product examples, never a hand-picked list.

**spotlight**: `SpotlightDraw` (seed, drawn_at, published order[]), `SpotlightSlot` (week_start, seller_id | "founding").

**service**
- `Question`: order_id, sub_order_id, customer, status (open | with_brand | answered | closed), deadline_at
- `QuestionMessage`: author (customer | dialedn | brand), body, created_at
- `ResponseMetric`: question_id, forwarded_at, brand_answered_at, hours

**analytics-events**: product_view, shipped (order paid → shipped, in days), response time. Events are aggregated, with no personal data and no cookies without consent.

**review-queue**: generic `ReviewItem` (type: seller | product | brand_shop | major_change, ref_id, status, reviewer). The current live state is not affected until approval.

**rbac**: roles (admin, customer_service, content, finance), with permissions per route. `FigureAccessLog` (user_id, seller_id, view, at).

**withdrawal**: `WithdrawalRequest` (order_id, sub_order_id, items[], submitted_at, text_version), linked to Medusa returns.

Future-ready, not built: tables or fields for membership, follows and alerts are only reserved in the model notes, with no code.

## 4. Hard rules, and how they are enforced

| Rule | Enforcement |
|---|---|
| All brands equal | No brand IDs or names in code or config. A CI grep test fails on any brand name outside seed data. Seed brands are fictional. |
| No paid visibility | No ranking fields on sellers. Default sorting is newest, then a stable tie-break by product id. A test checks that the order does not depend on the seller. |
| A brand never sees another brand's data | Every vendor route is scoped server-side through the authenticated seller id (middleware plus query filter). An integration test requests every vendor endpoint with another brand's IDs and expects 404/403. |
| Minimum customer data for brands | The vendor order serializer is a whitelist (name, shipping address, phone if required by the carrier, items). No email address. |
| The consumer only deals with DIALED/N | Brand email addresses never appear in storefront responses or emails. Covered by a snapshot test. |
| Comparison only with ≥5 brands | Computed server-side, returns only above/around/below. Tests cover 3 vs 5 brands. |

## 5. Risks

1. Mercur capture flow vs iDEAL | Wero (see §1). This is the first phase 1 spike.
2. Mercur/Medusa upgrade churn. Mitigation: pin versions, keep our logic in our own modules.
3. Stripe Connect onboarding for non-EU brands: supported countries and the platform's own country can limit which brands can onboard. Check per brand country.
4. Tax: DIALED/N as settlement merchant with non-EU sellers (OSS/IOSS, deemed supplier rules). OPEN, accountant. We keep the rules configurable.
5. Legal text and the withdrawal flow need lawyer review before launch.
6. Mockup, logo and decision documents are missing, so visual work cannot start.
7. Overselling: Medusa reservations must be tested under real concurrency. If needed, we add a row lock or a conditional update on the inventory level.
8. Mollie as an alternative: split payments must be enabled by Mollie, and iDEAL | Wero support with routing is not confirmed. This stays behind the interface.

## 6. Open points
See `docs/OPEN.md`.

## 7. Detailed plan for phase 1: Foundation

Goal: a running skeleton with the data model, auth, roles, payment provider in test mode, design tokens and seed data. No shop features yet.

1. **Re-verify versions** against the official Medusa, Mercur, Next.js and Stripe docs. Pin them.
2. **Spike (half a day): Mercur checkout with Stripe iDEAL | Wero in test mode.** Result: go with Mercur, or switch to the fallback. I report the result before continuing.
3. **Repo**: pnpm monorepo per §2, Node 22 LTS (`.nvmrc`), TypeScript strict, ESLint and Prettier, Husky pre-commit (lint-staged).
4. **Local infrastructure**: `docker-compose.yml` with Postgres 16, Redis 7, Mailpit (mail catcher) and MinIO (S3). Dev, test and prod config are separated through `.env.*`; only `.env.example` is committed.
5. **Backend**: Medusa + Mercur installed, our modules scaffolded with migrations (catalog-attributes, shipping-routes, marketplace-settings, consents, rbac, analytics-events). Other modules come in their own phases.
6. **Auth and roles**: Medusa auth for customer, admin user and seller actors. Rate limiting on login and forms. RBAC middleware plus the figure access log. Admin MFA enabled where supported.
7. **Payments**: a `PaymentProvider` interface in `packages/domain` with a Stripe test implementation. Webhook endpoint with signature verification and idempotency (`processed_webhook_events` table).
8. **packages/domain with tests first**: money allocation, shipping cost per brand (threshold below, at and above), commission split, fit (tolerance as a setting, missing data never fits), comparison (min group). Vitest, plus property-based tests with fast-check for money.
9. **Design tokens**: `packages/tokens` with colours, type scale, spacing and lines from the prompt. Accent set as a placeholder until the mockup arrives. Self-hosted Archivo (variable, width axis) and JetBrains Mono, subset, WOFF2.
10. **Storefront shell**: Next.js on port 5501 with the token layout, header (New, Shop, search, account, cart), footer, and a 404 page. Placeholder content only.
11. **Seed**: 5 fictional brands (4 EU, 1 non-EU), the category tree, attribute definitions per the table in prompt §8, the shipping route table with clearly fake test amounts, settings with test values, and some products and variants.
12. **CI**: GitHub Actions for typecheck, lint, unit tests and integration tests (Postgres and Redis services) on every PR.
13. **Tests run, commit on branch `phase-1-foundation`, report.**

How to check phase 1 yourself: `docker compose up -d`, `pnpm dev`, storefront at http://localhost:5501, admin at http://localhost:9000/app, portal at http://localhost:5502, mail at http://localhost:8025, `pnpm test`.

## 8. Conflicts found

- **The old `CLAUDE.md` vs the prompt.** The old file prescribes a single `index.html` with Tailwind CDN, placehold.co images, different fonts for headings and body, gradients and grain, and a Puppeteer path for another user (`C:/Users/nateh/...`). It also references `serve.mjs` and `screenshot.mjs`, which are not in the repo. The prompt prescribes Next.js, self-hosted fonts, Archivo for both headings and body (at different widths) and a raw look. The prompt wins. The old file is archived in `docs/archive/`, and the useful parts (interaction states, transform/opacity-only animation, no `transition-all`, screenshot comparison rounds) are kept in the new `CLAUDE.md`.
- The prompt's §3 asks for a commit at the end of each phase. Phase 0 is therefore committed on `phase-0-plan`.
