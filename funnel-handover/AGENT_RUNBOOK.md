# Agent Runbook — Funnel Handover Execution
1. Read `TRUTH_PACK.json`, `COMPLIANCE_RULES.md`, and `APPROVAL_QUEUE.md` before any edit or draft.
2. SEO & Indexing (`SEO_SCHEMA_SPEC.json`): Ensure `thebook.clandestino.kitchen` allows crawling, ships `sitemap.xml`, `hreflang` (`en`, `es`, `de`, `pt`), canonicals, and `Book` JSON-LD.
3. Copy & Cross-Sell (`COPY_SPEC.json`): Keep EN/ES/DE/PT copy aligned to live EPUB SKUs, audio/print coming-soon notices, and UTM-tagged links to `joestable.clandestino.kitchen/s-h-o-p`.
4. Fulfillment (`DELIVERY_SPEC.json`): Verify Stripe webhook signature checks, idempotency, and short-TTL signed links via `dl.clandestino.kitchen`; never expose raw R2 keys.
5. Outbound (`OUTBOUND_SPEC.json`): Generate partner/press/concierge drafts only; never auto-send or change discount codes.
6. Monitoring (`METRICS_SPEC.json`): Track checkouts by locale, cross-sell UTM clicks, webhook failures, and search indexing; route refunds, quotes, ad edits, and key changes to `APPROVAL_QUEUE.md`.