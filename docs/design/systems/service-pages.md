# Service pages

Serves: Show, then tell; Facts over adjectives
Code: `layouts/services/`, `content/services/`, `layouts/health-tech/`, `static/css/health-tech.css`, `content/health-tech/`
Owner: Douglas Kelly

<!--
Target: 250 lines or fewer; split into more pages when larger.
Deliberate choices carry a decision stamp: (<who>, <YYYY-MM-DD>[, <why>]).
-->

## Intent

> Draft, needs review by Douglas Kelly

A service page is a mini homepage for one kind of client, which staff send to a prospect of that kind (Douglas Kelly, 2026-11-26).

Agreed and built on `dev` (2026-11-30):
- A **Services** item replaces "Concept and Design" in the main menu; Concept and Design becomes a sub-page of Services (Douglas Kelly, 2026-11-26).
- `/services/` lists every service; each service has its own page with a curated list of case studies (Douglas Kelly, 2026-11-26).
- Services: Health and research apps; Museums and visitor attractions; Real-time 3D, digital twins and visuals; Games and playable experiences; VR and AR; AI tools and web platforms (Douglas Kelly, 2026-11-26).
- Each service page pulls its case studies from the projects automatically (title, image and summary come from the project), and which projects appear is chosen in the CMS, not in code (Douglas Kelly, 2026-11-26, so cards stay up to date when a project changes).

Still planned: the health-tech page is the model the other service pages grow towards (logos, quotes, process, contact form).

## Design

> Draft, needs review by Douglas Kelly

**Services** (`/services/`, `layouts/services/list.html`): hero with a one-line summary, a short intro (the section's Markdown body), then a card per service sorted by `weight`, each with an image (its `featured_image`, else its first case study's) and its `summary`, and a contact button. A service with `link` set (Health and research → `/health-tech/`) links there and has no page of its own (`build: render: never`) (Douglas Kelly, 2026-11-30, so Health Tech isn't duplicated). Editing that entry in the CMS may drop the `build` setting; check it still has no page after a CMS edit.

**Ways to start** (`/services/#ways-to-start`): below the service cards and above the contact button, an intro line and one card per fixed-price diagnostic product, each with name, price, who it is for, what it includes, a note on timing, credit and travel, and a "Book a call" button. Three cards side by side above 921px wide; one per row at 921px and below, so a phone never shows two side by side (Douglas, 2026-12-06). The button opens the same booking page as Contact's "Book a meeting" (its `url` in `data/contact_ctas.yaml`), in a new tab. An offer with `pay_url` set (a Stripe Payment Link, card and Bacs Direct Debit) also shows a primary "Pay now" button, and "Book a call" becomes an outlined secondary button beside it. Empty `pay_url` shows "Book a call" alone (Douglas, 2026-12-06, pay links not created yet). Payment is by Stripe, not GoCardless, because GoCardless saves nothing at these prices; see "Stripe Payment Links" below for the plan and setup steps (Douglas, 2026-12-06). The products come from `starting_points` in `content/services/_index.md` (not editable in the CMS). Prices are published so AI assistants quote ours instead of guessing from third parties (Douglas, 2026-12-06, from the AI and software services research). `static/llms.txt` repeats the products and prices; update both together.

**Stripe Payment Links** (planned, not created yet, so every `pay_url` is empty):
- One link each for UT Blueprint, UT Blueprint Plus and the **remote** Exhibit Rescue Audit. On-site audits vary in price, so they keep "Book a call" only (Douglas, 2026-12-06).
- Payment methods: cards, plus Bacs Direct Debit (Douglas, 2026-12-06, Bacs costs 1% capped at £4 against cards' 1.5% + 20p or 1.9% + 20p for premium cards). Bacs money arrives about 7 working days after payment, against about 2 for cards.
- VAT: the planned approach is VAT-inclusive link prices (£4,200, £7,800 and £3,540), with a VAT invoice sent from the accounts software, rather than Stripe Tax, which charges a fee per payment. Confirm with the accountant.
- Link settings: quantity fixed at 1; billing address, phone, business name and VAT ID collected; optional "Project or exhibit name" field; terms at `/terms-and-conditions/` must be accepted (check first that they cover the offers and the 60-day credit); after payment, redirect to the booking page so the client books a kick-off; receipt emails on.
- Douglas sets up the Stripe account and links himself:
  1. Sign up at stripe.com/gb with a shared UT email.
  2. Activate with company details, a director as representative and the payout bank account. Turn on two-step login and add a second admin.
  3. Under Settings → Payments → Payment methods, keep Cards on, turn Bacs Direct Debit on, and turn buy-now-pay-later methods off.
  4. Create the three products and links in Test mode, and pay with test card 4242 4242 4242 4242 to check the redirect and receipt.
  5. Recreate the products and links in live mode, because test links don't carry over.
- Then paste each `https://buy.stripe.com/...` link into its `pay_url`, build with Hugo 0.157.0, and check that 3 "Pay now" and 3 "Book a call" buttons appear before pushing to `dev`.

**Service page** (`/services/<slug>/`, `layouts/services/single.html`): dark site theme (Douglas Kelly, 2026-11-30, provisional: matches the rest of the site until the light-theme question below is settled); hero with the summary; Markdown body ("What we do", "How we work" or "Beyond the build"); "Case studies" cards from the `projects` slugs, in the order listed, each with the project's image, title and overview (draft and unlisted projects skipped); contact button and an "All services" link. Copy uses only facts from the case studies.

Service pages can carry their own visuals in the Markdown body: Real-time 3D holds the lighting, effects and character work from the retired Visual Effects and Characters and Animation case studies (Douglas Kelly, 2026-12-03).

**Concept and Design** is `content/services/concept-and-design/` with `type: concept-and-design`, so it keeps its own layout and shows as a Services card.

The only service page today is **Health Tech** (`/health-tech/`, also reached at `/health/` and `/co-design/`). It is not in any menu.

- It is the only light-themed page on the site (`data-force-theme="light"` and `static/css/health-tech.css`).
- It has no breadcrumbs.
- All copy is hard-coded in `layouts/health-tech/list.html`; editors can't change it in the CMS.
- Sections, top to bottom:
  1. Hero with "Get In Touch" (jumps to the contact form) and "Case Studies" (jumps to the projects).
  2. Client logo band (hard-coded, not from `data/clients.yaml`).
  3. Five capability cards.
  4. Four written quotes.
  5. Four case-study cards (Co-Cog, Co-Play, Breez Dental, Tale Together) with a "see all" link to `/projects/`. Their images, titles and summaries are hard-coded, so they don't update when the project changes.
  6. A four-step process and a pull quote.
  7. A contact form that opens the visitor's email app (`mailto:`), plus a plain email link.
- Visitors who have seen Health Tech get a "Back to Health Tech Page" link on every other page (see [site-shell-and-navigation](site-shell-and-navigation.md)).

## Values

> Draft, needs review by Douglas Kelly

| Value | Current | Lives in | Notes |
|-------|---------|----------|-------|
| URL and aliases | `/health-tech/`, `/health/`, `/co-design/` | `content/health-tech/_index.md` | |
| Meta description | "Accessible, gamified technology co-designed with researchers…" | `content/health-tech/_index.md` | |
| Featured case studies | co-cog, co-play, breez-dental, tale-together | `layouts/health-tech/list.html` | Hard-coded |
| Services order | Health 10, Museums 20, Real-time 3D 30, Games 40, VR and AR 50, AI and web 60, Concept and Design 70 | `weight` in `content/services/*/index.md` | |
| Theme | Light | `layouts/_default/baseof.html`, `static/css/health-tech.css` | |
| UT Blueprint | £3,500 + VAT; delivered within 2 weeks; half the fee credited against the first development cycle if UT builds within 60 days | `content/services/_index.md`, `static/llms.txt` | Price set from the £12–15k four-week cycle rate (Douglas, 2026-12-06) |
| UT Blueprint Plus | £6,500 + VAT plus workshop travel; delivered within 4 weeks; same credit | `content/services/_index.md`, `static/llms.txt` | Adds DBS-checked user workshops and a prototype (Douglas, 2026-12-06) |
| Exhibit Rescue Audit | From £2,950 + VAT remote, from £4,500 + VAT on site, plus travel | `content/services/_index.md`, `static/llms.txt` | Priced low as the way into museum work (Douglas, 2026-12-06) |

## Tried & rejected

- Paddle (Merchant of Record) for the Ways to start "Pay now" payments: Paddle doesn't accept human services such as consulting and design, these are mostly UK B2B sales where 20% VAT is simple, and its 5% + $0.50 costs about £210 on a £4,200 sale against about £63 with Stripe. Stripe Payment Links kept (Douglas, 2026-12-06). A Merchant of Record may still suit a future self-serve SaaS product.

## Open questions

- Do other service pages keep Health Tech's light theme, or follow the dark site theme? They use the dark theme for now. (bootstrap, 2026-11-26)
- Should the service pages' copy be editable in the CMS? (bootstrap, 2026-11-26)
- Should the Ways to start products and prices be editable in the CMS? They live only in `content/services/_index.md` front matter for now. (Douglas, 2026-12-06)
- Exhibit Rescue Audit is priced "from", so a fixed-price Payment Link doesn't fit it: leave it as Book a call only, or link the remote audit alone? (Douglas, 2026-12-06)
- Before `dev` goes live: are the Ways to start prices confirmed against what recent brief analyses actually cost? (Douglas, 2026-12-06)
- The Exhibit Rescue Audit card shows both the remote and on-site prices, but its pay link covers the remote audit only. Should its button read "Pay now (remote)"? That needs an optional `pay_label` field in the template. (Douglas, 2026-12-06)
- Museums and universities usually pay against a purchase order rather than by card. Should Ways to start say "We also invoice against purchase orders"? (2026-12-06, from the marketing research)
- Add a page worded the way a technician would search, such as "museum interactive keeps crashing", that leads to the Exhibit Rescue Audit? (2026-12-06, from the marketing research)
- The marketing plan these offers belong to is internal and not in this public repo. It is in Cortex at `how-we-work/marketing-strategy-2027.md`, which links to the full research in Google Drive. (2026-12-06)
