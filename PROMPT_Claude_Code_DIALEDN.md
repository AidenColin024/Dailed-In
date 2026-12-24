# Build DIALED/N — Launch 1.0

You are the lead engineer on DIALED/N. I am Aiden, the web developer. Reply to me in Dutch. Write all code, comments, commits and shop text in English.

## 1. What we are building

DIALED/N is a curated fingerboard webshop for consumers in the EU. Independent brands ("brand partners") sell through it and ship their own orders. To the consumer it is one shop: one look, one cart, one checkout, one contact point. The marketplace works behind the scenes. Expect 10–12 brands and 150–200 SKUs at launch.

Launch 1.0 is small in features and finished in quality. There are three interfaces:
1. **Storefront** for consumers
2. **Brand Partner Portal** for brands, with its own login and URL, separate from the consumer login
3. **Admin** for DIALED/N

## 2. Sources

Read these first if they exist in the repo:
- `docs/02_Decision_Log.md`: locked decisions. Newest entry wins; struck-through text is no longer valid.
- `docs/05_Bouwbrief_Launch_1.0.md`: full build brief
- `docs/04_Brief_Aiden_Productgegevens_en_filters.md`: product data and filters
- `design/Launch_mockup.html` and `design/screenshots/`: the look

Order of authority: Decision Log, then this prompt, then the build brief, then the mockup. If two sources conflict, tell me. If a file is missing, say so and continue with this prompt.

## 3. How to work

- Work in the phases of section 13, one at a time. **Start with phase 0 only, then stop and wait for my go.**
- At the end of each phase: run all tests, commit on a branch, and report briefly what works, how I can check it myself, and what is open. Then stop.
- Write tests first for money, shipping, order splitting, refunds, permissions and the fit function.
- Check current official documentation before using a framework or payment API. Do not rely on memory for versions or APIs.
- Do not invent business values. Anything marked OPEN becomes a setting or a clearly marked placeholder such as `[€X]`. Keep a list in `docs/OPEN.md`.
- Never add features outside this scope. Suggest them in `docs/LATER.md`.
- Create `CLAUDE.md` in phase 0 with the stack, commands, conventions and the hard rules of section 4.
- No real keys, customer data or payment data in code or Git. Use `.env`, and commit only `.env.example`.
- Use payment test mode only. Never deploy to production or spend money without my explicit yes.

## 4. Hard rules

1. All brands are treated equally. No exception in code, config or seed data for any brand, including Jalapeño, which is co-owned by the founder.
2. Visibility is never for sale. Build no ads, sponsored slots or paid ranking. Default sorting must not favour a brand.
3. A brand can never see another brand's data. Enforce this on the server and test it.
4. Brands receive only the customer data needed to ship an order.
5. The consumer only deals with DIALED/N. Never offer a brand's email address as a route for customer questions.
6. Only branded products. No second-hand and no private sellers.
7. No skill levels for consumers (no beginner/advanced/pro labels).
8. Always write the name as DIALED/N, in capitals.

## 5. Stack

No Shopify or other hosted shop platform. My starting preference:
- **Backend:** Mercur (open-source marketplace, MIT core) on Medusa v2, TypeScript, PostgreSQL, Redis
- **Storefront:** Next.js App Router, TypeScript, server-rendered
- **Payments:** Stripe Connect in test mode. The provider is OPEN (Stripe or Mollie), so keep provider code behind one interface. iDEAL | Wero must be supported.
- **Login:** the proven auth of the chosen base; never write your own password handling
- **Email:** a transactional email provider behind an interface, with a local mail catcher in development
- **Tests:** unit and integration tests, plus Playwright for main user flows

In phase 0, verify this choice against the requirements below. Compare it with plain Medusa v2 plus a custom marketplace module. Check maintenance, licence, multi-seller cart, split orders, partial refunds and payouts. List what works out of the box, what must be built, and what it costs to run. Give one recommendation and let me decide. Do not use modules that need a commercial licence without asking.

## 6. Storefront

**General**
- English only and euro only. Prices include VAT. Delivery addresses in the EU only.
- Build ready for more languages, currencies, shipping zones and customs data, but keep these switched off and hide the switches.
- Menu: **New** (Drops, Coming soon) and **Shop** (categories). Plus search, account and Cart. Learn, Magazine and Events are not in the menu.
- "Back in stock" is only a product label.
- Pages: About, Contact, Shipping, Returns (14-day right of withdrawal), Terms, Privacy, For brands (with application form), 404. Legal text is a marked placeholder until a lawyer supplies it.
- Include an online withdrawal function for orders. Mark its wording and flow for legal review.
- Cookie banner: only necessary cookies on by default. Refusing is as easy as accepting.

**Homepage**
- Spotlight block. Opening week: all founding brands together, titled "Founding brands". After that one brand per week, in an order drawn by lot and published. It shows the brand's maker story.
- "Build your set-up" button, new products and drops, categories, buying guides.

**Categories**
- Decks, Trucks, Wheels, Completes, Accessories, Obstacles. Also Set-up, Merchandise and DIY; hide these three while empty.
- Category pages mix all brands. Filters come from the category's product fields. Show only filter values that exist.
- Filter state is in the URL. Link the matching buying guide at the top and beside the relevant filter.

**Product page**
- Photos, name, brand (links to brand shop), price, variants, stock, specifications from fixed fields.
- "Ships from", delivery time, this brand's shipping cost and free-shipping threshold.
- For brands outside the EU: clear label with longer delivery and extra costs.
- On decks: a "Trucks that fit" block and a "Build your set-up" button.
- schema.org Product data. No reviews.

**Brand shop**
- Five required blocks: header with logo (always first), brand text (max. about 80 words), maker story, products with filters, seller details (always last).
- Optional blocks at launch: photo gallery, video, featured drop or collection.
- The brand chooses content, optional blocks and the order between header and seller details. DIALED/N controls all styling.

**Content**
- Makers archive with every maker story.
- Five buying guides: Choosing a deck; Matching deck and trucks; Choosing wheels; Choosing griptape; Your first set-up. Product examples come from filters, never from a hand-picked list.
- Manage this content in the admin, structured so it can later move to Magazine and Learn without a rebuild.

**Set-up mode**
- A mode inside the normal shop, off by default, started with "Build your set-up".
- Steps: Deck → Trucks → Wheels → Griptape → Overview. Every step can be skipped.
- Show only parts that fit. At launch: truck width against deck width, at variant level. The tolerance is OPEN: make it a setting and use a marked test value.
- If width data is missing, do not show the product as fitting.
- When a choice adds a new brand, show the extra shipping cost immediately.
- The overview adds everything to the cart at once. Keep choices during the visit. Completes are not part of this mode.

**Account**
- Guest checkout is always possible. The optional account has order history and saved addresses.
- Account deletion on request. Keep only the order data the law requires.
- Keep the data model extendable for membership, following brands and alerts. Do not build these now.

## 7. Cart, checkout and shipping

- One cart, one checkout and one payment for all brands. Group items per brand and state that each brand ships its own parcel.
- Shipping per brand = a fixed amount per route (from zone → to country). The table is the same for all brands and is editable in the admin. No cap, no consolidation, no subsidy by DIALED/N.
- Free shipping per brand above one threshold, equal for all brands, editable in the admin and paid by the brand. Cart text: "€X more at [brand] for free shipping".
- If a route has no amount, block checkout for that route with a clear message. Never charge €0 by accident.
- Brand outside the EU: the consumer must tick a separate, not pre-ticked box saying the order ships from outside the EU with extra costs and longer delivery. Store the tick with the exact text, text version and time on the order.
- Show VAT and customs costs before payment where known. Tax and customs treatment is OPEN (accountant): make rules configurable and do not hard-code my or your interpretation.
- One consumer order contains one sub-order per brand. Each has its own items, shipping, status, tracking, returns and refunds.
- On payment, split the amount: commission to DIALED/N, the rest plus shipping to the brand. Commission rate is OPEN and set in the admin. Store the rate used on each sub-order, so later changes never affect old orders.
- Prevent overselling when two consumers buy the last item at the same time.
- Webhooks must be verified and idempotent. Payments, refunds and chargebacks update order status automatically.
- Follow the money format of the chosen base. Never use floating-point arithmetic for money. The sum of all parts must equal the amount paid.
- Order confirmation shows what arrives from each brand.

**Emails to the consumer:** order confirmation grouped per brand, shipping confirmation per brand with tracking, return confirmation, refund, answer to a question.
**Emails to the brand:** new order, forwarded question, return requested, payout made.
All emails come from a DIALED/N address in the DIALED/N look.

## 8. Product data

One source: what a brand enters at upload drives filters, fit function, set-up mode, product page, search and structured data.

- A product has shared data. A variant holds what differs: colour, graphic, width, SKU, stock, and optionally price and photos. Filters and fit work on variants.
- Fixed choices or numbers for every filter field, never free text. Sizes in mm, weight in grams.
- Field definitions per category are data, so fields can be added without a rebuild. Each has type, unit, required yes/no, allowed range and help text.

| Category | Starting fields |
|---|---|
| Decks | width, shape, concave, length, wheelbase |
| Trucks | width, height (low/high) |
| Wheels | material, diameter, shape (street/bowl), bearings yes/no |
| Completes | deck width, bearings yes/no |
| Accessories | type; for griptape: foam or tape, thickness |
| Obstacles | type (rail, ledge, ramp, park), material |

Every product also has: name, brand, short description, price, photos with alt text, weight, packed dimensions, country of origin, HS code, ships from, delivery time, stock per variant.

## 9. Brand Partner Portal

- **Onboarding:** application, approval by DIALED/N, identity check through the payment provider.
- **Settings:** seller details, shipping country and zone, delivery time, contact person for DIALED/N, verification status.
- **Products:** short form with variants, measuring instructions, photo requirements, validation, save as draft, duplicate, CSV template per category with a clear error report, stock per variant. Submit for review.
- **Brand shop builder:** choose, order and fill blocks, preview, submit for review. The live version stays online while changes are reviewed.
- **Orders:** see own sub-orders, choose carrier, enter tracking, update status.
- **Questions:** answer questions forwarded by DIALED/N, with a visible deadline.
- **Returns and refunds** for own sub-orders, including partial ones.
- **Payouts:** sales, commission, shipping and payout.
- **Dashboard:** GMV, orders, conversion, product views, days to ship, return rate, share of multi-brand orders, payout due and date; product table with views, sold and stock; to-do list.
- **Comparison:** show only "above / around / below median". Never names, ranks or other brands' amounts. Show it automatically only when the group has at least 5 brands; otherwise show nothing. Enforce this on the server.

## 10. Admin

- **Overview:** GMV, take rate, orders, visitors and source, conversion. Per brand: GMV, orders, conversion, days to ship, returns, cancellations, sold-out variants, response time.
- **Assortment against launch gate:** at least 10 live brands and 150 SKUs; Decks at least 3 brands; Trucks, Wheels, Completes, Accessories and Obstacles at least 2 each.
- **Signals:** late shipping, many returns, empty stock, missing photos, slow answers. Thresholds are settings. Actions: send message, offer help. Do not build formal sanctions; the rules are OPEN.
- **Orders and customer service:** all orders with sub-orders; question inbox with status open / with brand / answered / closed; answer directly or forward to the right brand; send the brand's answer to the consumer from DIALED/N; disputes and chargebacks.
- **Reviews before going live:** brands, products, brand shops and major changes.
- **Spotlight:** draw the order by lot, store and publish it, rotate weekly.
- **Settings:** commission, shipping amounts per route, free-shipping threshold, fit tolerance, signal thresholds, maximum response time.
- **Content:** guides, makers archive, legal pages.
- **Roles:** role-based access, so a customer service role can see orders and questions but not figures per brand. Log who viewed figures per brand.

Record product views, shipping times and response times from the first phase in which they occur. Use privacy-friendly analytics that respects cookie consent.

## 11. Design

It must feel like a high-end website with an underground skate and DIY character: photo-led, raw and direct. Not a standard shop template, not cartoony, no fake tape. It must be easy to shop, and designed for phones first.

Use the mockup for look and layout. Rebuild it as clean components; do not copy its code. Starting tokens:
- Background `#0E0E0E`, text `#EDEDE8`, panels `#151514`, muted `#8A8A85`, product photo background `#F4F3EE`
- One accent colour, used sparingly. The mockup picks one at random per visit from a small set; read the set from the mockup.
- Headings: Archivo, extra condensed (width 62%), weight 900, uppercase, tight line height
- Labels, buttons and navigation: JetBrains Mono, 12px, uppercase. Body: Archivo, normal width
- Editorial photos in high-contrast black and white, colour on hover. Product photos always in full colour.
- Square corners, thin lines, 1440px maximum width
- Load fonts from our own server

The mockup still contains old parts. **Do not build:** Learn, Magazine and Events, NL/EN and currency switches, reviews and star ratings, WhatsApp, gift options, favourites, sticker or music features, "Drop 01 · Jalapeño × DIALED/N". Jalapeño is a normal brand, not a collaboration.

If the mockup files are missing, build with these tokens and ask me for screenshots before finishing the visual design. Put all tokens in one place. Use the supplied logo files; never redraw the logo.

## 12. Quality

- WCAG 2.1 AA: keyboard use, visible focus, contrast, labels, reduced motion.
- Good Core Web Vitals on a mid-range phone. Optimised images.
- Clear loading, empty and error states in all three interfaces.
- SEO: metadata, sitemap, canonical URLs, clean URLs.
- Server-side validation and authorisation on every endpoint, rate limits on login and forms, safe file uploads, two-factor login for admin if the base supports it (otherwise report the options).
- Separate development, test and production environments. Automatic database back-ups with a tested restore.
- CI runs type check, lint and tests on every pull request.

## 13. Phases

**0. Plan.** Read sources, verify the stack, then deliver: recommendation, architecture, data model, list of open points and risks, `CLAUDE.md`, and a detailed plan for phase 1. No feature code. **Stop.**
1. **Foundation:** repository structure, environments, CI, data model, auth and roles, payment provider in test mode, design tokens, seed data with 5 fictional brands (one outside the EU).
2. **Portal basics:** application, settings, products, variants, stock, CSV; admin approval.
3. **Catalogue:** categories, filters, product page, search, "Trucks that fit".
4. **Cart and checkout:** shipping per brand, thresholds, non-EU tick, split payment, sub-orders, refunds, emails.
5. **Brand shops and content:** block builder, homepage, spotlight, makers archive, guides, information pages.
6. **Set-up mode.**
7. **Consumer account.**
8. **Service and dashboards:** customer service, admin overview, signals, brand dashboard, comparison.
9. **Hardening:** full test run, accessibility, performance, security, restore test, import of real data from at least 3 brands.

## 14. Done when these tests pass

- One checkout with items from 3 brands creates 3 sub-orders. Each brand sees only its own, and the split adds up to the cent.
- Shipping and free-shipping threshold are correct just below, at and just above the threshold.
- A non-EU order cannot be paid without the tick, and the tick is stored.
- One item from one brand in a multi-brand order can be returned and refunded; other sub-orders do not change.
- Sending the same payment webhook twice changes nothing the second time.
- Two simultaneous purchases of the last item result in one order.
- A brand that requests another brand's order, product or figures by ID is refused.
- With 3 brands no comparison is shown; with 5 brands it is.
- Set-up mode and "Trucks that fit" never show a part that does not fit.
- A question about one sub-order reaches the right brand, the answer goes to the consumer through DIALED/N, and response time is recorded.
- A brand can enter a product with variants and build its shop without help.
- Guest checkout works, and an account can be deleted.
- All emails are sent in the test environment.
- Spotlight rotates in the drawn order.

## 15. Start now

Do phase 0. Ask me at most 5 questions, only where the answer changes the architecture, each with your recommendation. Then stop and wait for my go.
