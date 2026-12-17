---
page_id: SOURCE-SUMMARY-0119
title: Kalshi Get Order Queue Position
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0120
sources:
- SRC-0120
- SRC-0121
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-order-queue-position
---

# Kalshi Get Order Queue Position

## Citation

SRC-0120 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/orders/get-order-queue-position.md) · [Immutable capture](../../raw/sources/SRC-0120-kalshi-get-order-queue-position.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

What does a queue position measure at a particular price level?

## Findings and Important Claims

- [CLM-0355] Queue position counts only contracts ahead at the same price and on the same side, excluding better prices. [SRC-0120, lines 15, 107–117]
- [CLM-0356] A non-resting order in live data can still return 200 and the count ahead of its former place, even zero. Archived canceled or fully executed orders return 404. [SRC-0120, line 15]

## Limitations

A non-resting order can still return a successful response with zero contracts ahead until archival [SRC-0120, line 15 and lines 107–117].

## Related Evidence and Conflicts

Order reads may lag. Neither a zero queue count nor a single delayed read establishes a fill. [SRC-0120, line 15] [SRC-0121, line 15]

## Relevance to Invariant and Open Questions

Invariant needs independent order status to interpret a zero position. Even a confirmed place at the front leaves execution time unknown.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
