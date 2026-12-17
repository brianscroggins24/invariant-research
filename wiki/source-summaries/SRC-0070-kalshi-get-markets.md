---
page_id: SOURCE-SUMMARY-0069
title: Kalshi Get Markets
page_type: source-summary
status: superseded
created_at: '2026-12-03'
updated_at: '2026-12-16'
source_id: SRC-0070
sources:
- SRC-0070
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Get Markets

> Historical capture. See [SRC-0119](SRC-0119-kalshi-get-markets-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

SRC-0070 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/api-reference/market/get-markets.md) · [Immutable capture](../../raw/sources/SRC-0070-kalshi-get-markets.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0257] Kalshi Get Markets permits one timestamp family per query. Creation bounds allow unopened/open or no status, close bounds closed or none, and settlement bounds settled or none. [SRC-0070, Filter matrix, lines 7–18 and parameters lines 179–254]
- [CLM-0258] Metadata update-time bounds are incompatible with status and other filters except mve_filter=exclude, with an optional series_ticker only with that exclusion. [SRC-0070, Filter matrix, lines 11–16 and parameters lines 191–215]
- [CLM-0259] Get Markets applies cursor paging and time sorting except for event_ticker-only or tickers-only selection, which ignores limit and returns all matches unordered. [SRC-0070, Paging and ordering, lines 20–26 and parameters lines 146–168]

## Limitations

- Bounds use Unix seconds. paused is an enum value without matrix guidance. Not a historical as-of query.
- Update bounds do not capture ordinary trading changes.
- An undecodable cursor silently restarts. Changed close times can skip or repeat tickers. Filtered listings can lag.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
