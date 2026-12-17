---
page_id: SOURCE-SUMMARY-0107
title: Kalshi Cancel Order (V2), 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0108
sources:
- SRC-0108
- SRC-0131
- SRC-0128
related_pages:
- PLATFORM-0002
tags:
- kalshi
- cancel-order-v2
---

# Kalshi Cancel Order (V2), 2026-12-16 capture

## Citation

SRC-0108 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/orders/cancel-order-v2.md) · [Immutable capture](../../raw/sources/SRC-0108-kalshi-cancel-order-v2-2026-12-16.md). Previous version [SRC-0059](SRC-0059-kalshi-cancel-order-v2.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How does Kalshi route a cancellation and report the quantity canceled?

## Findings and Important Claims

- [CLM-0233] Cancel Order V2 auto-routes by `market_ticker` when `exchange_index` is omitted. Without either field the shard defaults to 0. Explicit auto-routing with −1 requires `market_ticker`. [SRC-0108, lines 15–19, 95–107]
- [CLM-0234] CancelOrderV2Response requires `order_id`, `reduced_by` and `ts_ms`. The last two fields give the remaining quantity canceled and matching-engine processing time in Unix milliseconds. [SRC-0108, lines 159–185]
- [CLM-0329] A cancellation sent to the wrong shard can return 404 even though the target order is still resting. [SRC-0108, lines 15–19, 87–90]

## Limitations

The introduction lists `client_order_id` and omits `ts_ms`. The response schema makes the identifier optional and the timestamp required [SRC-0108, line 15 and lines 159–185].

## Related Evidence and Conflicts

Read a missing order in light of both shard selection and post-close cancellation. Either can affect the response. [SRC-0131, lines 151–163] [SRC-0128, lines 81–83]

## Relevance to Invariant and Open Questions

Invariant can distinguish a confirmed cancellation from a failed lookup. A missing order on one shard leaves its status on other shards unresolved.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
