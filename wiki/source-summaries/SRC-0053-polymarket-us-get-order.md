---
page_id: SOURCE-SUMMARY-0052
title: "Polymarket US Get Order"
page_type: source-summary
status: reviewed
created_at: 2026-10-14
updated_at: 2026-11-08
source_id: SRC-0053
sources:
  - SRC-0053
related_pages:
  - PLATFORM-0003
tags:
  - polymarket-us
  - official-documentation
  - execution-semantics
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Get Order](https://docs.polymarket.us/api-reference/orders/get-order), SRC-0053. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0053-polymarket-us-get-order.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

Authenticated GET /v1/order/{orderId} requires a string order identifier and declares success and error responses (lines 13–58). Its response wraps an Order object, whose fields describe original, cumulative filled, and remaining unfilled contract quantity, order state, average price, commission totals, and timestamps (lines 61–143). Detailed lifecycle text separates accepted/resting NEW from received-but-unprocessed PENDING_NEW and PENDING_CANCEL (lines 229–251). (SRC-0053.)

## Important Claims

- CLM-0217: As captured on 2026-10-14, the Get Order schema describes quantity, cumQuantity, and leavesQuantity as number/double fields for original, cumulative filled, and remaining unfilled contract quantity respectively. (SRC-0053, Order schema, lines 68–97).
- CLM-0218: As captured on 2026-10-14, OrderState describes NEW as accepted by the matching engine and resting, PENDING_NEW as received but not processed, and PENDING_CANCEL as a cancel request received but not processed. (SRC-0053, OrderState, lines 229–251).

## Limitations and Ambiguities

The response and Order properties lack required lists; a schema property does not prove universal runtime presence. No read freshness, linearizability, terminal-state finality, cancellation winner, event completeness, or poll/retry policy is established. Timestamps do not calibrate network or processing latency. Quantities are number/double rather than the string type used for Execution.lastShares in the Create Order page (SRC-0052, lines 236–240).

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

Detailed pending-state semantics are more specific than the concept guide's shorthand (SRC-0050, lines 44–52), but neither establishes a complete transition graph. This authenticated account/order view is separate from public gateway market data. A canceled state must not be equated with zero historical filled quantity without further evidence.

## Wiki Pages Affected

Potential future integration into the [Polymarket US platform synthesis](../platforms/polymarket-us.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

Which response fields and state/quantity relationships are guaranteed at terminal states? Can a read lag an execution or cancellation, and how would that be evidenced?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/us-get-order-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `33176b4a37ad6ab08cf91c3fa18bf1d761d3111b6b83f5b66f1c8ff9c2fc93b9`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
