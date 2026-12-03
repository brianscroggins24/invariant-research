---
page_id: SOURCE-SUMMARY-0050
title: "Polymarket US Prices & Market Data"
page_type: source-summary
status: reviewed
created_at: 2026-10-14
updated_at: 2026-11-08
source_id: SRC-0051
sources:
  - SRC-0051
related_pages:
  - PLATFORM-0003
tags:
  - polymarket-us
  - official-documentation
  - execution-semantics
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Prices & Market Data](https://docs.polymarket.us/concepts/market-data), SRC-0051. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0051-polymarket-us-prices-and-market-data.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

The conceptual guide describes a central limit order book with buy bids and sell asks/offers, and defines BBO as highest bid and lowest ask (lines 21–34). A non-immediately filled limit order rests as maker liquidity; a crossing limit order is described as immediately matching (lines 36–42). It illustrates binary price/payoff intuition and names open, pre-open, suspended, halted, and expired market states (lines 9–19, 44–58). No API operation or authentication contract appears. (SRC-0051.)

## Important Claims

- CLM-0211: As captured on 2026-10-14, the Prices & Market Data guide describes bids as buy orders, asks/offers as sell orders, and BBO as the highest bid and lowest ask. (SRC-0051, The order book, lines 21–34).
- CLM-0212: As captured on 2026-10-14, the guide describes a non-immediately filled limit order as resting maker liquidity and a limit order crossing the best opposite price as immediately matching. (SRC-0051, How trades happen, lines 36–42).

## Limitations and Ambiguities

The best-price and immediate-execution prose is conceptual, not a guarantee that arbitrary size executes at BBO or that a recorded snapshot remains executable. It supplies no full-book array ordering, tie/duplicate policy, queue priority, timestamp accuracy, atomicity, or synchronization guarantee. Price-as-probability prose is not empirical calibration. Simplified settlement/state descriptions do not settle exceptional resolution rules or exact settlement timing.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

This extends the US conceptual evidence beyond the earlier book schema (SRC-0049), but does not by itself establish a complete mapping from captured book entries into trusted executable outcomes. Do not import international token semantics. Preserve the distinction between a conceptual best price and a realized fill.

## Wiki Pages Affected

Potential future integration into the [Polymarket US platform synthesis](../platforms/polymarket-us.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

Which book-side and price-coordinate mappings can be established across the reviewed US concept and endpoint evidence? What additional evidence would be needed for quantity-dependent or time-dependent execution estimates?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/us-market-data-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `6a1ea5a7e8da1ba072f2b9856224727b0cc2b713f5bdc1887329eee5150dd7f0`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
