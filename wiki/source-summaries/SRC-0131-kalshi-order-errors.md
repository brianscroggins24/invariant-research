---
page_id: SOURCE-SUMMARY-0130
title: Kalshi Order Errors
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0131
sources:
- SRC-0131
- SRC-0109
- SRC-0113
related_pages:
- PLATFORM-0002
tags:
- kalshi
- order-errors
---

# Kalshi Order Errors

## Citation

SRC-0131 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/order_errors.md) · [Immutable capture](../../raw/sources/SRC-0131-kalshi-order-errors.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How can the outcome of a Predictions order request be established after a failed response?

## Findings and Important Claims

- [CLM-0382] A 408, server error, timeout or lost response can leave the order outcome unknown. Kalshi calls for reconciliation before resubmission. [SRC-0131, lines 43–47, 125–132]
- [CLM-0383] A `client_order_id` is reserved while the order is open within its subaccount and shard. An amendment can change it and continued protection after closure is not guaranteed. [SRC-0131, lines 134–143]
- [CLM-0384] An immediate-or-cancel order can receive 201 with no fills. The specific 409 `fill_or_kill_insufficient_resting_volume` rejection means nothing traded. [SRC-0131, lines 49–64, 105–106]
- [CLM-0385] A cancel routed to the wrong shard can return 404 `not_found` or `insufficient_shard_balance` and leave the original order untouched. [SRC-0131, lines 151–163]
- [CLM-0386] Create and cancel batches can fail preliminary checks as a whole. Accepted batches can return per-entry failures including uncertain outcomes within HTTP 201 or 200. [SRC-0131, lines 165–182]

## Limitations

Client ID protection can end immediately when an order closes, and asynchronous reads can briefly return an earlier state or 404 [SRC-0131, lines 125–143, 207–209].

## Related Evidence and Conflicts

The fractional-size rejection example is conditional. The April changelog describes broad fractional support on active Predictions markets and the fixed-point guide qualifies eligibility by market. [SRC-0131, line 77] [SRC-0109, lines 3290–3298] [SRC-0113, lines 87–102]

## Relevance to Invariant and Open Questions

Invariant can distinguish a transport failure from a confirmed rejection. A missing immediate read leaves the first attempt's effect uncertain.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
