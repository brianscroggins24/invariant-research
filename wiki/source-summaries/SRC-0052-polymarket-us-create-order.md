---
page_id: SOURCE-SUMMARY-0051
title: "Polymarket US Create Order"
page_type: source-summary
status: reviewed
created_at: 2026-10-14
updated_at: 2026-11-08
source_id: SRC-0052
sources:
  - SRC-0052
related_pages:
  - PLATFORM-0003
tags:
  - polymarket-us
  - official-documentation
  - execution-semantics
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Create Order](https://docs.polymarket.us/api-reference/orders/create-order), SRC-0052. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0052-polymarket-us-create-order.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

API request: authenticated POST /v1/orders uses the US trading API and Ed25519 authentication headers (lines 13–56). CreateOrderRequest formally requires marketSlug; prose adds conditional requirements such as price for limit orders and either intent or outcomeSide plus action (lines 59–123). Quantity is number/double, monetary Amount.value is a decimal string, and execution lastShares is a string (lines 73–78, 144–159, 236–240). Maker-only, TIF, synchronous execution, slippage, and cash-quantity options are documented. Response: id and optional-schema executions are described, with execution events encompassing fills, cancels, and rejects; event fields include order state, time, trade ID, aggressor and collected commissions (lines 124–135, 227–286). Lifecycle enums distinguish received-but-unprocessed from accepted/resting states (lines 457–479). (SRC-0052.)

## Important Claims

- CLM-0213: As captured on 2026-10-14, the US CreateOrderRequest schema declares quantity as number/double and supports decimal quantities when minimumTradeQty is below 1; Amount requires value and currency and declares value as a decimal string. (SRC-0052, CreateOrderRequest.quantity, lines 73–78; Amount, lines 144–159).
- CLM-0214: As captured on 2026-10-14, the request description requires either intent or outcomeSide plus action, gives outcomeSide priority if both encodings are set, and says participateDontInitiate rejects an order that would immediately match. (SRC-0052, CreateOrderRequest, lines 82–102).
- CLM-0215: As captured on 2026-10-14, synchronousExecution is documented to wait for filled, rejected, canceled, or expired status up to maxBlockTime seconds; CreateOrderResponse describes executions when synchronous execution was requested. (SRC-0052, CreateOrderRequest and CreateOrderResponse, lines 111–135).
- CLM-0216: As captured on 2026-10-14, Execution.lastShares is a string that may contain fractional quantities, aggressor distinguishes taker from maker, and an execution event may represent a fill, cancel, reject, or other event. (SRC-0052, Execution schema, lines 227–286).

## Limitations and Ambiguities

Do not turn properties without a required list into venue-guaranteed required response fields. Decimal format is not a complete lexical grammar or currency allowlist. The maxBlockTime option is not a measured latency distribution, default timeout, or proof of complete execution history at timeout. Slippage configuration and legPrices do not establish cross-order or cross-venue atomicity. The quantity schema is not universal whole-contract sizing. No operation was called.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

The quoted Amount.value example here is internally consistent with its string schema, but does not retroactively resolve SRC-0049's numeric-example inconsistency. Retain US-only semantics; intent and outcomeSide/action encodings need reconciliation with the conceptual YES-price model (SRC-0050, lines 9–22) before a trusted mapping is asserted. Authenticated order APIs do not remove the reviewed anonymous public-book exemption (SRC-0046, SRC-0047, SRC-0049).

## Wiki Pages Affected

Potential future integration into the [Polymarket US platform synthesis](../platforms/polymarket-us.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

What is the precise price coordinate for every supported alternate intent encoding? What does a synchronous timeout return, and which fields are guaranteed across terminal and pending states?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/us-create-order-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `a4522215dc4c588dd8be7902f223b77e91313c82a32b42f9ca5d32299a26aad8`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
