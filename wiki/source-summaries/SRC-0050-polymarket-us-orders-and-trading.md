---
page_id: SOURCE-SUMMARY-0049
title: "Polymarket US Orders & Trading"
page_type: source-summary
status: reviewed
created_at: 2026-10-14
updated_at: 2026-11-08
source_id: SRC-0050
sources:
  - SRC-0050
related_pages:
  - PLATFORM-0003
tags:
  - polymarket-us
  - official-documentation
  - execution-semantics
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Orders & Trading](https://docs.polymarket.us/concepts/orders), SRC-0050. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0050-polymarket-us-orders-and-trading.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

Conceptual model: one YES instrument per market; selling YES is presented as equivalent to buying NO, and order prices refer to YES (lines 9–22). The page distinguishes limit and market orders, GTC/GTD/IOC/FOK policies, pending/open/partial/filled/terminal states, and long/short positions (lines 24–59). Opposite-direction trading is described as closing a position (lines 63–70). It does not specify API fields or authentication. (SRC-0050.)

## Important Claims

- CLM-0208: As captured on 2026-10-14, the Orders & Trading guide describes one YES instrument per market, selling YES as equivalent to buying NO, and order prices as referring to the YES side. (SRC-0050, The YES/NO model, lines 9–22).
- CLM-0209: As captured on 2026-10-14, the guide describes IOC as filling available quantity and canceling the rest, while FOK must fill completely or not at all. (SRC-0050, Time in force, lines 33–42).
- CLM-0210: As captured on 2026-10-14, the guide distinguishes pending, open, partially filled, filled, and canceled/expired/rejected lifecycle labels. (SRC-0050, What happens after you place an order, lines 44–52).

## Limitations and Ambiguities

The lifecycle shorthand at line 52 says canceled/expired/rejected means the order did not fill. Read alongside partial fills, this does not establish that cancellation reverses past executions. Claims of immediate market execution and closing at any time do not establish available liquidity, latency, queue priority, or guaranteed exit. The buying-power description is not a complete margin or collateral model. No live or calibrated execution evidence is supplied.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

Keep US single-instrument language separate from the international Polymarket token architecture in PLATFORM-0001. The separately captured US Create Order API (SRC-0052, lines 90–102) also exposes outcomeSide/action and intent fields; this concept page alone does not define all price-coordinate interactions for those alternatives. The abbreviated terminal-state wording requires care, not an assumption of zero prior fills.

## Wiki Pages Affected

Potential future integration into the [Polymarket US platform synthesis](../platforms/polymarket-us.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

Which lifecycle and price-coordinate distinctions are required for a bounded analytical use? What evidence, if any, specifies cancellation ordering and alternate order-encoding semantics?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/us-orders-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `5b14ddc46f49241d2aee6c5e4fec14f8b7c26ebcf5449970706754c841008bad`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
