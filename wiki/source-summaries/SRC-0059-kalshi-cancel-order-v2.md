---
page_id: SOURCE-SUMMARY-0058
title: "Kalshi Cancel Order (V2)"
page_type: source-summary
status: superseded
created_at: 2026-10-14
updated_at: '2026-12-16'
source_id: SRC-0059
sources:
  - SRC-0059
related_pages:
  - PLATFORM-0002
tags:
  - kalshi
  - official-documentation
  - execution-semantics
---

# Source Summary

> Historical capture. See [SRC-0108](SRC-0108-kalshi-cancel-order-v2-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

Kalshi, [Kalshi Cancel Order (V2)](https://docs.kalshi.com/api-reference/orders/cancel-order-v2), SRC-0059. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0059-kalshi-cancel-order-v2.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

The page declares DELETE /portfolio/events/orders/{order_id}, with required path order ID, optional subaccount, exchange routing parameters, and operation-level authentication (lines 70–131). Auto-routing requires market_ticker. Success returns order_id, reduced_by and ts_ms as required fields; client_order_id is optional. reduced_by is the remaining count canceled at cancellation time, and ts_ms is matching-engine cancellation-processing time in epoch milliseconds (lines 137–163). Count values are fixed-point strings with fractional support (lines 164–172). The response is not a full order object. (SRC-0059.)

## Important Claims

- CLM-0233: As captured on 2026-10-14, Cancel Order V2 documents omitted exchange_index as auto-routing when market_ticker is supplied and otherwise defaulting to 0; market_ticker is required for auto-routing, including explicit exchange_index −1. (SRC-0059, Operation query parameters, lines 84–99).
- CLM-0234: As captured on 2026-10-14, CancelOrderV2Response requires order_id, reduced_by and ts_ms; reduced_by is the remaining count canceled at cancellation time, and ts_ms is matching-engine cancellation-processing time in Unix epoch milliseconds. (SRC-0059, CancelOrderV2Response, lines 137–163).

## Limitations and Ambiguities

Processing-time metadata and canceled quantity do not prove cancellation beats a competing fill, expose cumulative historical fills, guarantee clock synchronization, or establish retry/idempotency behavior. The prose response list is abbreviated; the schema also requires ts_ms. Do not substitute this richer response for the US empty cancellation response. The documented rate cost and endpoint fields remain mutable.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

This is a new cancellation-specific source, not a refresh of SRC-0025. It complements rather than replaces placement semantics. Operation authentication overrides empty global security in this artifact; it does not resolve the distinct public market-data documentation conflict.

## Wiki Pages Affected

Potential future integration into the [Kalshi platform synthesis](../platforms/kalshi.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

What additional evidence would be necessary to reconcile canceled remaining quantity with fills around cancellation? Which routing and subaccount facts are actually needed for a bounded analytical use?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/kalshi-cancel-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `a455b33a87c917ca22954b4d7fdb655b9ab49b17cfe1310bb556ab8991da4404`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.

Metadata clarification: registry version 1 denotes this page's first captured artifact, not the API's V2 generation. The registry records the actual downloaded official .md URL, as older Kalshi records do. The validator initially conflated the canonical page's API-version suffix (and its repetition in notes) with an artifact revision; the capture revision was not fabricated to satisfy that heuristic. The validator itself is unchanged.
