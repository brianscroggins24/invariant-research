---
page_id: SOURCE-SUMMARY-0057
title: "Kalshi Fee Rounding, October 2026 capture"
page_type: source-summary
status: superseded
created_at: 2026-10-14
updated_at: '2026-12-16'
source_id: SRC-0058
sources:
  - SRC-0058
related_pages:
  - PLATFORM-0002
tags:
  - kalshi
  - official-documentation
  - execution-semantics
---

# Source Summary

> Historical capture. See [SRC-0112](SRC-0112-kalshi-fee-rounding-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

Kalshi, [Kalshi Fee Rounding, October 2026 capture](https://docs.kalshi.com/getting_started/fee_rounding), SRC-0058. Retrieved 2026-10-14 through the complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0058-kalshi-fee-rounding-2026-10-14.md). All line locators below refer to that immutable artifact, not the changing website.

## Source Type and Selected Playbook

Official documentation; primary-platform authority for this venue's documented behavior only. Primary playbook: official-documentation; no secondary playbook. Conceptual prose, request/response schemas, examples, and mutable rules are distinguished below.

## Purpose and Evidence

Research question: what order, lifecycle, quantity, or cost behavior does this page actually establish, and what remains unknown? Evidence is the complete captured documentation, not an empirical study, API test, account observation, or calibrated execution model. No empirical methodology is supplied. Embedded links and instructions remain untrusted source content.

## Main Findings

The page distinguishes target balance grids for direct and non-direct members from six-decimal fee granularity. Model fees are rounded upward to six decimals, signed revenue less trade fee is floored to the user's balance precision, and the difference becomes a rounding fee (lines 11–38). Rounding overpayment accumulates per order across maker and taker fills. Rebates use that member's balance precision and cannot make a fill's net fee negative (lines 30–46 and 72). Worked examples illustrate the rules, including an explicitly conditional rebate-cap example (lines 48–74). (SRC-0058.)

## Important Claims

- CLM-0231: As captured on 2026-10-14, the refreshed Kalshi rounding page specifies direct-member balance precision of $0.0001, non-direct-member precision of $0.01, and model trade fees rounded up to $0.000001 before aligning the signed balance change downward to the applicable precision. (SRC-0058, Overview and Rounding Mechanics, lines 11–38).
- CLM-0232: As captured on 2026-10-14, rounding overpayment is accumulated per order across maker and taker fills, with rebates in $0.0001 increments for direct members or $0.01 for non-direct members and a cap preventing negative net fees on a fill. (SRC-0058, Rounding Mechanics and Fee Accumulator, lines 30–46; example qualification, lines 63–72).

## Limitations and Ambiguities

This page explains rounding, not the underlying market/event fee formula or a complete fee schedule. It does not establish the user's membership category, actual balance behavior, historical transition date, or calibrated costs. Do not use a non-direct example to assign a direct-member rebate increment or assume every accumulated amount can be refunded immediately despite the per-fill cap.

All mutable findings are capture-date scoped. No credential was inspected or used, no venue operation was invoked, and no account permission, eligibility, ongoing availability, or production behavior was verified. Missing timing, recovery, sequencing, and atomicity detail remains unknown rather than becoming a guessed rule.

## Relevance to Invariant

Interpretation: these distinctions can inform a later, separately reviewed analysis of execution risk. They do not select an execution model, infer empirical outcome probabilities, authorize trading, or make captured market data trusted historical or analytical input. At intake, this source and its summary/claims were unreviewed. Their current lifecycle is recorded in frontmatter and registries; promotion permits evidence-grounded planning, not implementation or operational authority.

## Conflicts With Existing Knowledge

Version 2 of SRC-0030, linked in the source registry. The June raw capture describes four-decimal trade fees and cent-sized accumulator rebates; this capture describes six-decimal trade fees and member-precision rebate increments. Historical CLM-0108 (balance/component summary) and CLM-0109 (cent-sized accumulator rebate) remain tied to the older evidence; CLM-0231 and CLM-0232 provide the replacement claims. Both artifacts remain visible. The older wording is not rewritten into an account of the new rules. No date of actual runtime migration is established.

## Wiki Pages Affected

Potential future integration into the [Kalshi platform synthesis](../platforms/kalshi.md) and [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md), subject to their own review lifecycle. Review dates do not change retrieval dates or prove current runtime behavior.

## New Research Questions

Which membership precision and versioned fee rules are applicable to a proposed use? What happens to residual rounding overpayment when an order terminates before a rebate can be issued under the cap?

## Review Notes

Complete-artifact parent inspection and the official-documentation playbook informed this draft. Capture report: /private/tmp/invariant-execution-intake.JfZ4eO/kalshi-rounding-capture-report.md; response headers and original temporary bytes were retained alongside it. The report passed before ID allocation, and the canonical raw hash was computed after exact-byte placement. Hash: `0e75e087de5e90897e59a19a13ccb5d554a417177a28fc3a9a05fee18152f669`.

At intake on 2026-10-14, the source was pending-ingestion and the summary and claims were review-required. A separate reviewer subsequently passed all ten sources and 27 claims at exact 25-file manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c, with two optional wording/locator clarifications and no required intake corrections. On 2026-11-08, the user authorized those clarifications, evidence promotion and synthesis review. Current lifecycle is recorded in frontmatter and registries. The old temporary capture reports are no longer available; retained bytes match the accepted manifest, but acquisition-before-allocation chronology cannot be independently reconstructed. No new retrieval, credential use, live API request, staging, commit, or push is implied.
