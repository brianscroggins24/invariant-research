---
page_id: SOURCE-SUMMARY-0053
title: "Polymarket US Cancel Order"
page_type: source-summary
status: reviewed
created_at: 2026-10-14
updated_at: '2026-12-16'
source_id: SRC-0054
sources:
  - SRC-0054
  - SRC-0053
  - SRC-0108
related_pages:
  - PLATFORM-0003
tags:
  - polymarket-us
  - official-documentation
  - execution-semantics
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Cancel Order](https://docs.polymarket.us/api-reference/orders/cancel-order), SRC-0054. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0054-polymarket-us-cancel-order.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

The page documents authenticated POST /v1/order/{orderId}/cancel with a required orderId path parameter and a required JSON request body (lines 13–63). CancelOrderRequest exposes marketSlug but does not list it as required (lines 64–72). The HTTP 200 response schema is an empty object (lines 73–75). It also declares 400, 401 and 500 response categories. (SRC-0054.)

## Important Claims

- CLM-0219: As captured on 2026-10-14, the Cancel Order page declares authenticated POST /v1/order/{orderId}/cancel, a required orderId path parameter, and a required body whose marketSlug property has no required declaration. (SRC-0054, Operation, parameters, requestBody and CancelOrderRequest, lines 13–72).
- CLM-0220: As captured on 2026-10-14, the Cancel Order HTTP 200 response references CancelOrderResponse, defined as an object with no properties. (SRC-0054, Responses and CancelOrderResponse, lines 51–57 and 73–75).

## Limitations and Ambiguities

A required body is not the same as a required marketSlug property. An empty successful response contains no canceled quantity, cumulative fill quantity, processing timestamp, or final order-state field. Do not infer cancellation timing, idempotency, safe retries, no prior fills, or a winner in a cancel-versus-fill race. No request was sent.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

The Kalshi V2 cancellation schema includes the reduced quantity and processing timestamp (SRC-0108, lines 159–185). The Polymarket US response leaves those details unspecified. Its order query separately distinguishes pending cancellation (SRC-0053, lines 229–251). Neither operation establishes the order of events across requests.

## Wiki Pages Affected

Potential future integration into the [Polymarket US platform synthesis](../platforms/polymarket-us.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

What does successful cancellation acknowledge relative to matching-engine processing, and how are partial executions around cancellation reflected in a subsequent order view?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/us-cancel-order-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `a7e222d352ab655cfe6411d8341fb4b56fcb48b6081a3bf861ce0be2340b0dbc`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
