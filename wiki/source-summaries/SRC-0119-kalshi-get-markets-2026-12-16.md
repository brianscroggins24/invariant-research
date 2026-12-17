---
page_id: SOURCE-SUMMARY-0118
title: Kalshi Get Markets, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0119
sources:
- SRC-0119
- SRC-0117
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-markets
---

# Kalshi Get Markets, 2026-12-16 capture

## Citation

SRC-0119 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/market/get-markets.md) · [Immutable capture](../../raw/sources/SRC-0119-kalshi-get-markets-2026-12-16.md). Previous version [SRC-0070](SRC-0070-kalshi-get-markets.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do filters, sorting and cursors affect the coverage of a market search?

## Findings and Important Claims

- [CLM-0258] Metadata update-time bounds are incompatible with status and other filters except `mve_filter=exclude`, with an optional `series_ticker` only with that exclusion. [SRC-0119, lines 17–26, 203–226]
- [CLM-0259] Get Markets applies cursor paging and time sorting except for `event_ticker`-only or tickers-only selection, which ignores limit and returns all matches unordered. [SRC-0119, lines 30–36]
- [CLM-0353] Get Markets permits a single time-filter family. Creation bounds allow unopened, open, paused or no status. Close and settlement bounds allow their respective status or none. [SRC-0119, lines 17–26, 189–202, 259–272]
- [CLM-0354] The status filter tests stored state. A market stored as active past its close can match both open and closed filters while its returned status is closed. [SRC-0119, lines 259–272]

## Limitations

When results are sorted by close time, changes to that time can cause omissions or duplicates. An undecodable cursor can silently restart pagination [SRC-0119, lines 33–36].

## Related Evidence and Conflicts

Get Event suggests a bounded listing by event. A first request with only event_ticker and limit falls into the unpaged case described here. [SRC-0117, lines 97–105] [SRC-0119, lines 30–36]

## Relevance to Invariant and Open Questions

Invariant can assess the completeness of market samples. Finishing a scan alone cannot establish that every qualifying market appeared exactly once.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
