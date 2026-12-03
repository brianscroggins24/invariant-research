---
page_id: SOURCE-SUMMARY-0054
title: "Polymarket US Fee Schedule"
page_type: source-summary
status: superseded
created_at: 2026-10-14
updated_at: 2026-11-08
source_id: SRC-0055
sources:
  - SRC-0055
related_pages:
  - PLATFORM-0003
tags:
  - polymarket-us
  - official-documentation
  - execution-semantics
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Fee Schedule](https://docs.polymarket.us/fees), SRC-0055. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0055-polymarket-us-fee-schedule.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

Time scope: the capture distinguishes the schedule described as currently effective from announced rebate changes at 1 PM ET on October 19, 2026 and termination of the additional weekly crypto maker rebate at 8 AM ET on October 15 (lines 9–75). The standard fee formula is Theta × contracts × price × (1 − price), with standard and Table Tennis taker coefficients and a then-current flat maker coefficient (lines 77–101). Standard rules specify half-even cent rounding and a downward-only adjustment to aggressive-order fill charges so cumulative collected commissions do not exceed the rounded cumulative exact fee; maker rebates are independent per fill (lines 235–239). Combo taker executions have a separate curve applied to the whole combo, not individual legs (lines 295–305). Tables, worked examples, volume-based rebates, and execution-report integration notes are retained in the artifact. (SRC-0055.)

## Important Claims

- CLM-0221: As captured on 2026-10-14, the US fee page's then-current standard formula is Theta × C × p × (1 − p), with taker coefficient 0.0695, Table Tennis taker coefficient 0.10, and flat maker coefficient −0.0125; combo fees are separately scoped. (SRC-0055, Standard Trading Fees, lines 77–101).
- CLM-0222: As captured on 2026-10-14, the standard fee rules specify nearest-cent half-even rounding; aggressive multi-fill charges may only be reduced so cumulative commission does not exceed the half-even-rounded cumulative exact fee, while maker rebates are calculated independently per fill. (SRC-0055, Standard Fee Rules, lines 235–239).
- CLM-0223: As captured on 2026-10-14, the page announces volume-based maker and taker rebate tiers beginning October 19, 2026 at 1 PM ET and the end of the additional weekly crypto maker rebate on October 15, 2026 at 8 AM ET, while stating taker fee coefficients are unchanged. (SRC-0055, Update to rebates and upcoming schedule, lines 9–38).
- CLM-0224: As captured on 2026-10-14, the combo taker fee curve is C × p × [0.0695 × (1 − p) + 0.06 × (1 − p)^4], applied to the combo execution as a whole, and combo fills carry no maker rebate. (SRC-0055, Combo Taker Fees, lines 295–305).

## Limitations and Ambiguities

Every coefficient, tier, and effective-date statement is captured documentation, not proof of live implementation or any account's eligibility. Do not collapse current and announced future schedules, apply standard fees to combos or Table Tennis without the documented distinctions, or treat examples as a complete executable specification. Publication/update date is not stated; the October 7 effective label is not a publication date. The partner execution-report scaling note (lines 127–129) must not be imposed on the separately captured retail REST schemas. Uncaptured linked partner material is not evidence. The page does not calibrate latency or fills.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

No earlier governed US fee schedule exists here. The page contains multiple effective periods: the current flat maker coefficient and announced tiered coefficients are time-scoped, not interchangeable. Interpretation: the combo section's statement that taker tiers/cadence are unchanged describes that section's fee distinction, not a cancellation of the explicitly dated upcoming rebate change. Generic canceled/expired/rejected no-fee prose (lines 429–445) does not establish refunds of already executed portions.

## Wiki Pages Affected

Potential future integration into the [Polymarket US platform synthesis](../platforms/polymarket-us.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

For a future analytical use, which explicit effective period, market fee category, account tier, and per-fill aggregation rules apply? Does any unresolved rounding boundary require additional official detail before deterministic use?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/us-fees-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `6238db420a89c8602c4773be626116f0ef63a3b2a4835b79dfc2243ded4cb8a3`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
