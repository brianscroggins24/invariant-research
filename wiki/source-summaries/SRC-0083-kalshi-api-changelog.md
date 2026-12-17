---
page_id: SOURCE-SUMMARY-0082
title: Kalshi API Changelog
page_type: source-summary
status: superseded
created_at: '2026-12-03'
updated_at: '2026-12-16'
source_id: SRC-0083
sources:
- SRC-0083
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi API Changelog

> Historical capture. See [SRC-0109](SRC-0109-kalshi-changelog-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

SRC-0083 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/changelog.md) · [Immutable capture](../../raw/sources/SRC-0083-kalshi-api-changelog.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0283] Kalshi's April 17 changelog says active Predictions markets support fractions, and the July 9 entry removes the legacy REST fractional_trading_enabled field. [SRC-0083, April 17 entry, lines 3045–3053 and July 9 entry, lines 2087–2096]
- [CLM-0284] Kalshi identifies price_ranges as per-market price bands and documents bands on the price_level_structure_updated lifecycle event. [SRC-0083, Dynamic price structure, lines 2116–2129 and July 2 lifecycle entry, lines 2162–2176]

## Limitations

- Absence of the old flag does not imply whole-unit-only sizing. Distinguish Predictions and Perps.
- A structure label is not a complete grid. Validate the actual market's ranges at the applicable revision.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
