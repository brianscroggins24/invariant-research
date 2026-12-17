---
page_id: SOURCE-SUMMARY-0109
title: Kalshi Create Order (V2), 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0110
sources:
- SRC-0110
- SRC-0131
related_pages:
- PLATFORM-0002
tags:
- kalshi
- create-order-v2
---

# Kalshi Create Order (V2), 2026-12-16 capture

## Citation

SRC-0110 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/orders/create-order-v2.md) · [Immutable capture](../../raw/sources/SRC-0110-kalshi-create-order-v2-2026-12-16.md). Previous version [SRC-0057](SRC-0057-kalshi-create-order-v2-2026-10-14.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

What can a successful order creation response reveal about fills and resting quantity?

## Findings and Important Claims

- [CLM-0094] Create Order V2 requires the access key, signature and timestamp headers. The request requires ticker, side, count, price, `time_in_force` and `self_trade_prevention_type`. [SRC-0110, lines 114–128]
- [CLM-0095] Create Order V2 quotes in YES prices. A bid buys YES and an ask sells YES. Expiring orders use `good_till_canceled` with `expiration_time`. GTT is invalid and `immediate_or_cancel` excludes `expiration_time`. [SRC-0110, lines 168–204, 290–299]
- [CLM-0227] Create Order V2 restricts `reduce_only` to `immediate_or_cancel`. Its required ticker enables auto-routing when `exchange_index` is omitted. [SRC-0110, lines 224–229, 241–247]
- [CLM-0228] CreateOrderV2Response describes `fill_count` as immediately filled contracts, IOC `remaining_count` as the final state after canceling unfilled contracts, and `average_fee_paid` as the volume-weighted average fee per contract, present only when `fill_count` is positive. [SRC-0110, lines 248–289]
- [CLM-0229] The count schema accepts zero to two decimal places and emits two. The generic dollar schema describes two to four request decimals for most fields and up to six response decimals, subject to field and market constraints. [SRC-0110, lines 300–316]
- [CLM-0230] Under `taker_at_cross`, previously matched partial fills stand when the taker is canceled. Under maker, the resting maker is canceled and matching continues. [SRC-0110, lines 317–327]
- [CLM-0336] Create Order returns 201 for acceptance. The post-placement `remaining_count` records the quantity left resting, which can be zero. [SRC-0110, lines 77–85, 248–273]
- [CLM-0337] Post-only orders require `good_till_canceled`. Crossing orders are rejected with 400 on single creation or an entry error inside a batch 201. [SRC-0110, lines 205–212]
- [CLM-0338] Kalshi documents 410 `deprecated_v1_order_endpoint` for removed legacy order writes under /portfolio/orders. [SRC-0110, lines 15, 77–83]

## Limitations

The documented uniqueness check for an optional client ID covers open orders within a subaccount and shard [SRC-0110, lines 147–153].

## Related Evidence and Conflicts

An immediate-or-cancel response can report zero fills with HTTP 201. An ambiguous transport failure needs separate reconciliation. [SRC-0131, lines 43–64, 105–106, 125–143]

## Relevance to Invariant and Open Questions

Invariant can separate acceptance from continued exposure. The client ID alone cannot establish whether an earlier attempt already filled and closed.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
