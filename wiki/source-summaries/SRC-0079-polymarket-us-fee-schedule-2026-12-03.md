---
page_id: SOURCE-SUMMARY-0078
title: Polymarket US Fee Schedule, December 2026 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0079
sources:
- SRC-0079
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Fee Schedule, December 2026 capture

## Citation

SRC-0079 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/fees.md) · [Immutable capture](../../raw/sources/SRC-0079-polymarket-us-fee-schedule-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0273] The fee schedule announces a 70% API straight-trade taker rebate from November 21, 2026 at 00:01 ET through December 31, on gross fees at coefficient 0.0695. [SRC-0079, API taker rebate announcement, lines 9–18]
- [CLM-0274] The November 25, 2026 at 21:45 ET schedule lists API taker base coefficient 0.0695 and app/web volume-tier coefficients 0.11, 0.10, 0.09 and 0.0695. [SRC-0079, Taker fee rates and new-account window, lines 20–54]
- [CLM-0275] Standard fee rounding uses half-even cents and aggressive-order cumulative adjustments. A separate combo taker curve is applied to the whole combo execution with no maker rebate. [SRC-0079, Standard Fee Rules, lines 258–262 and Combo Trading, lines 311–346]

## Limitations

- The special combo promotion is pending. This does not prove a particular order received the rebate or establish a later extension.
- Channel, product, account treatment, overrides and as-of time matter. The coefficient is set at insertion.
- Do not apply the straight-trade fee schedule to combo legs or assume separately submitted orders are atomic.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0055](SRC-0055-polymarket-us-fee-schedule.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
