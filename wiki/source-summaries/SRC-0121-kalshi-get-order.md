---
page_id: SOURCE-SUMMARY-0120
title: Kalshi Get Order
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0121
sources:
- SRC-0121
- SRC-0131
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-order
---

# Kalshi Get Order

## Citation

SRC-0121 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/orders/get-order.md) · [Immutable capture](../../raw/sources/SRC-0121-kalshi-get-order.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How reliable is an order lookup immediately after a write?

## Findings and Important Claims

- [CLM-0357] Get Order can briefly return the prior state or 404 immediately after a write. The `user_orders` stream also updates asynchronously. [SRC-0121, lines 15, 76–80]
- [CLM-0358] The order schema describes `cancel_order_on_pause` but says order reads currently omit that creation setting. [SRC-0121, lines 261–266]

## Limitations

The guide gives no upper bound for read delay. It lists `cancel_order_on_pause` in the schema while saying current reads omit it [SRC-0121, line 15 and lines 261–266].

## Related Evidence and Conflicts

Immediate reads and the private stream may both lag an order change. The error guide calls for reconciliation before repeating an uncertain submission. [SRC-0121, line 15] [SRC-0131, lines 125–143]

## Relevance to Invariant and Open Questions

Invariant can distinguish delayed observations from confirmed order changes. Recovering the pause setting requires evidence from order creation.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
