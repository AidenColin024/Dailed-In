# OPEN points

Business values and decisions that are not ours to invent. Each becomes an admin setting or a clearly marked placeholder (`[€X]`, `[TEST VALUE]`).

| # | Topic | Owner | How it is handled in code |
|---|---|---|---|
| 1 | Payment provider: Stripe or Mollie | Aiden / founder | `PaymentProvider` interface; Stripe test implementation first |
| 2 | Commission rate | Founder | Admin setting; stored per sub-order |
| 3 | Shipping amounts per route (zone → country) | Founder | Admin table; seed uses fake test values; missing route blocks checkout |
| 4 | Free-shipping threshold | Founder | Admin setting, one value for all brands |
| 5 | Fit tolerance truck width vs deck width | Founder / brands | Admin setting; `[TEST VALUE]` in seed |
| 6 | Tax and customs treatment (VAT, OSS/IOSS, non-EU sellers, deemed supplier) | Accountant | Configurable rules; nothing hard-coded |
| 7 | Legal texts: Terms, Privacy, Returns, withdrawal flow wording | Lawyer | Marked placeholders; withdrawal flow flagged for legal review |
| 8 | Signal thresholds (late shipping, returns, stock, photos, answers) | Founder | Admin settings |
| 9 | Maximum response time for brand answers | Founder | Admin setting |
| 10 | Rules for sanctions on brands | Founder | Not built; only "send message" / "offer help" |
| 11 | Accent colour set | From mockup | Placeholder until `design/Launch_mockup.html` is supplied |
| 12 | Logo files | Aiden | Needed before visual design; never redrawn |
| 13 | Hosting provider and region (EU) | Aiden | Phase 1 runs locally on Docker; decision needed before phase 9 |
| 14 | Transactional email provider | Aiden | `EmailProvider` interface; Mailpit in dev |
| 15 | Privacy-friendly analytics tool | Aiden | Interface, consent-aware; first-party events for product views |
| 16 | DIALED/N sending email address and domain | Aiden | Env variable |
| 17 | Spotlight draw method (seed / witness) for public order | Founder | Stored seed + published order |
| 18 | Carriers list for brands | Founder | Admin-editable list |
| 19 | Customer data a carrier needs (phone number yes/no) | Founder / legal | Whitelist in vendor serializer, configurable |
| 20 | Missing source docs: Decision Log, Bouwbrief, Product data brief, mockup | Aiden | Plan made from prompt only |
