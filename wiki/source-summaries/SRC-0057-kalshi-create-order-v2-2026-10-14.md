---
page_id: SOURCE-SUMMARY-0056
title: "Kalshi Create Order (V2), October 2026 capture"
page_type: source-summary
status: superseded
created_at: 2026-10-14
updated_at: '2026-12-16'
source_id: SRC-0057
sources:
  - SRC-0057
related_pages:
  - PLATFORM-0002
tags:
  - kalshi
  - official-documentation
  - execution-semantics
---

# Source Summary

> Historical capture. See [SRC-0110](SRC-0110-kalshi-create-order-v2-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

Kalshi, [Kalshi Create Order (V2), October 2026 capture](https://docs.kalshi.com/api-reference/orders/create-order-v2), SRC-0057. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0057-kalshi-create-order-v2-2026-10-14.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

API request: authenticated POST /portfolio/events/orders uses YES-side bid/ask pricing, fixed-point count/price strings, required TIF and self-trade prevention, and optional flags (lines 108–222, 265–302). Response: required order_id, fill_count, remaining_count and ts_ms distinguish immediate fills and post-placement remaining quantity; IOC remaining_count is after canceling unfilled contracts. Conditional fields describe volume-weighted average fill price and volume-weighted average fee per contract, not total order fees (lines 223–264). This refresh adds an IOC requirement for reduce_only, subaccount-restricted-key guidance, changed exchange routing language, and signature-algorithm alternatives relative to SRC-0025. Self-trade prevention explicitly preserves earlier matched partial fills when canceling the taker and continues matching after canceling the maker (lines 292–302). (SRC-0057.)

## Important Claims

- CLM-0227: As captured on 2026-10-14, the refreshed Create Order V2 request says reduce_only orders are rejected unless time_in_force is immediate_or_cancel; omitted exchange_index auto-routes when ticker is provided and otherwise defaults to 0. (SRC-0057, CreateOrderV2Request.reduce_only and exchange_index, lines 199–222).
- CLM-0228: As captured on 2026-10-14, CreateOrderV2Response describes fill_count as immediately filled contracts, IOC remaining_count as the final state after canceling unfilled contracts, and average_fee_paid as the volume-weighted average fee per contract, present only when fill_count is positive. (SRC-0057, CreateOrderV2Response, lines 223–264).
- CLM-0229: As captured on 2026-10-14, the V2 fixed-point count schema accepts request strings with 0–2 decimal places and emits two-decimal response strings with 0.01-contract granularity; most dollar request fields accept 2–4 decimal places and responses up to 6, subject to market price-level structure. (SRC-0057, FixedPointCount and FixedPointDollars, lines 275–291).
- CLM-0230: As captured on 2026-10-14, the self-trade prevention description says taker_at_cross cancels the taker while preserving already matched partial fills, whereas maker cancels the resting maker order and continues matching. (SRC-0057, SelfTradePreventionType, lines 292–302).

## Limitations and Ambiguities

No measured latency, queue priority, fill probability, full transition graph, retry safety, or cross-order atomicity is supplied. A post_only property without detailed text is not a complete rejection policy. Price-level structure constrains valid ticks; generic precision is not market-specific tick validation. Signature alternatives are documentation, not credential inspection or permission to alter existing signing policy.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

Version 2 of SRC-0025, with original raw bytes preserved. The source registry records the supersession link; historical claims remain discoverable. CLM-0094 and CLM-0095 retain the unchanged request semantics with refreshed provenance; CLM-0228 and CLM-0230 are the more precise replacements for CLM-0096 and CLM-0097. The old capture exposed reduce_only without stating an IOC-only restriction, described exchange routing differently, and documented only RSA-PSS in the signature field; the new page states IOC-only, ticker auto-routing, and RSA-PSS or Ed25519 according to key algorithm. Record this as a documentary version change without inventing its runtime effective date. It does not resolve the separate Kalshi market-data authentication conflict.

## Wiki Pages Affected

Potential future integration into the [Kalshi platform synthesis](../platforms/kalshi.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

Which versioned endpoint rules would apply to the exact proposed analytical scope? Are market tick/fee-category and self-trade constraints needed for that scope, or explicitly excluded?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/kalshi-create-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `48105893f53ca9e2e340fe34cadfaa659d38d792ab2470b57e2f53036e5d15d8`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
