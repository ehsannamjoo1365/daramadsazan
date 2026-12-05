# Mini-app concept: Product Comparison Brief
Date: 2026-12-05
Status: concept/specification only; compatible with current static prototype; no commerce transaction.

## Problem and audience
Shoppers comparing several options often lose track of why one product fits their needs. This small utility lets users compare sample catalog items against manually selected criteria and create a shareable decision brief. Audience: adults 18+; not a financial or safety-critical recommendation engine.

## Market evidence and competitors
- FindMini's Nov 2026 market report shows Shopping & Services is a growing Mini App category in its catalog, though search demand varies and the category is competitive: https://www.findmini.app/read/what-are-telegram-mini-apps/
- Alternatives: Google Sheets, spreadsheet templates, comparison sites, and retailer product filters. Differentiator: lightweight Persian RTL comparison card using the existing sample catalog as demo data.
- Market signal is directional; validate with interviews and landing-page tests before monetization.

## Value proposition
A transparent side-by-side checklist for features, intended use, pros/cons, and personal priorities—without implying real stock, checkout, or verified pricing.

## UX and age
18+ initial audience. Flow: choose sample items → select comparison criteria → add personal notes → review side-by-side matrix → export/share a static brief. Do not collect payment or identity data.

## MVP
- Read sample catalog records
- Compare up to 3 items
- User-defined criteria and notes
- Responsive Persian RTL comparison view
- Local-only save/export
No real-time stock, order, payment, referral attribution, seller account, or commission ledger.

## Monetization hypothesis
Free utility; later B2B branded comparison pages for merchants ($9–$19/month) after merchant interviews. This is a hypothesis only, not an implemented checkout or promised revenue.

## Architecture and data
Static frontend compatible with current HTML deployment. Local state only. Data shape: comparison_sets(id, title, item_ids[], criteria[], notes, updated_at) in localStorage; no database/API required for MVP. If server sync is added later, use authenticated ownership and deletion/export controls.

## Risks and cost
Very low prototype cost. Risks: illustrative product data being mistaken for real availability/prices, undisclosed affiliate bias, consumer-protection requirements. Label all sample records clearly and disclose any future commercial relationship.

## Success metrics
Comparison completion, export/share rate, repeat use, and user-reported decision clarity.

## Roadmap
1. Confirm catalog data schema (0.5 day).
2. Build comparison matrix (1–2 days).
3. Add local save/export and accessibility pass (1 day).
4. User testing with 5–8 adults (2 days).

## Repository fit
Current `daramadsazan` README documents responsive sample catalog and local referral prototype only; it explicitly says stock, cart, checkout, payment, server attribution, and commission ledger are not implemented. Existing mini-apps path was absent at inspection. No order/payment features are proposed.
