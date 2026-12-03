---
page_id: SOURCE-SUMMARY-0055
title: "Polymarket US Fractional Contracts"
page_type: source-summary
status: reviewed
created_at: 2026-10-14
updated_at: 2026-11-08
source_id: SRC-0056
sources:
  - SRC-0056
related_pages:
  - PLATFORM-0003
tags:
  - polymarket-us
  - official-documentation
  - execution-semantics
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Fractional Contracts](https://docs.polymarket.us/learn/trading/basics/fractional-shares), SRC-0056. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0056-polymarket-us-fractional-contracts.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

The page describes most markets as supporting 0.01-contract steps, with a small number, mostly futures, remaining whole-contract-only (line 9). For a dollar-denominated purchase, the amount covers trading fees and purchases contracts rounded down to that market's step size; leftovers remain cash (lines 11–15, 28–32). The worked example explicitly omits fees to illustrate quantity rounding (lines 17–26). It is explanatory documentation, not a market-specific metadata listing or order API schema. (SRC-0056.)

## Important Claims

- CLM-0225: As captured on 2026-10-14, the Fractional Contracts guide says most US markets trade in 0.01-contract steps, while a small number, mostly futures, remain whole-contract-only. (SRC-0056, Opening explanation and Key Points, lines 9 and 28–32).
- CLM-0226: As captured on 2026-10-14, the guide says dollar-amount purchases cover trading fees, round down to the market's contract step, and leave unused funds in cash; its numerical example explicitly omits the fee. (SRC-0056, How It Works and Example, lines 11–26).

## Limitations and Ambiguities

Do not impose a universal 0.01 step on all markets, infer a particular market's current step, or treat the fee-free example as a fee-aware sizing algorithm. No rollout/effective date is supplied. The page does not specify slippage treatment, multi-price allocation, complete per-market precision metadata, latency, or queue behavior.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

This capture does not support a blanket whole-contract-only assumption. Earlier discovery descriptions are not governed source evidence and are not retained as a venue guarantee. Reconcile market-dependent sizing with the Create Order schema's minimumTradeQty condition (SRC-0052, lines 73–78) during review; neither proves every market's actual step.

## Wiki Pages Affected

Potential future integration into the [Polymarket US platform synthesis](../platforms/polymarket-us.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

Which reviewed per-market metadata would select the correct increment, and how does a cash budget interact with fees and multiple execution prices?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/us-fractional-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `a884f08f93aaf9ddc33155edb0a2c201c90b8d1f5ace98c55bcdc39563cf792f`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
