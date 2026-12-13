# Mini-app concept: Product Comparison Canvas
Date: 2026-12-13
Status: specification only; not a checkout, order or affiliate tracking implementation.

## Problem / audience / age
Shoppers and small merchants need a transparent way to compare product attributes before deciding what to research next. Adult general consumers and independent shop owners, 18+.

## Market evidence
Shopify's 10 Dec 2026 affiliate marketing overview reports US affiliate ad spend at $12.42B in 2025 (+11.3% YoY) and describes growing creator partnerships and AI-assisted product discovery: https://www.shopify.com/blog/affiliate-marketing-statistics
EMARKETER's 13 Nov 2026 analysis describes AI and creator commerce reshaping affiliate marketing: https://www.emarketer.com/content/affiliate-marketing-ecosystem-trends-2026
Competitors: Google Shopping, PriceRunner, ShopSavvy, spreadsheet comparison templates. Differentiation: Persian RTL comparison sheet with source/date transparency, not price tracking or purchase execution.

## Value proposition
Compare a small set of sample or manually entered products across user-defined criteria. Every price/attribute is labelled with source and last-checked date; no fake live inventory or purchase status.

## UX
1. Choose comparison category.
2. Add 2–4 products manually or from the existing sample catalog.
3. Define criteria (price, warranty, material, dimensions).
4. View side-by-side comparison and missing-data warnings.
5. Export/share a read-only comparison sheet.

## MVP
- Manual/sample product input.
- Configurable comparison criteria.
- Side-by-side responsive table.
- Source/date field and missing-data warnings.
- Local save/export.
- No cart, checkout, payment, inventory, order, affiliate attribution or commission.

## Architecture
Start as a separate static frontend module compatible with the current lightweight HTML/JS project. Keep local data only. Later API and relational storage require separate authentication and schema review; do not add to existing commerce backend until it exists.

## Data model / API
Local schema: `comparison_id, title, products[{name, attributes, source_url, checked_at}], criteria[], created_at`.
Possible later API: `POST /api/comparisons`, `GET /api/comparisons/:id`, `DELETE /api/comparisons/:id`; validate URL schemes and sanitize text. No server API in this proposal.

## Monetization hypothesis
Free basic comparisons; proposed $3 one-time export pack or $4/month for saved comparison collections, subject to local payment availability and consumer-law review. No payments currently exist.

## Roadmap
1. Build static comparison form.
2. Add validation and accessible table.
3. Add JSON/CSV export.
4. Test mobile usability with shoppers.
5. Explore catalog import only after product data rights and quality are clear.
6. Evaluate payment options only after legal/operational review.

## Cost / privacy / legal
Very low hosting cost; no paid APIs. Minimize user data and default to local storage. Risks: misleading prices, stale data, affiliate disclosure rules and product-claim liability. Clearly mark sample data and disclose any future commercial relationship.

## Success metrics
Comparisons completed, export rate, mobile completion time, repeat usage, missing-source rate and user trust feedback. Revenue is unproven.
