---
page_id: SOURCE-SUMMARY-0106
title: Kalshi Batch Create Orders (V2)
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0107
sources:
- SRC-0107
- SRC-0131
related_pages:
- PLATFORM-0002
tags:
- kalshi
- batch-create-orders-v2
---

# Kalshi Batch Create Orders (V2)

## Citation

SRC-0107 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/orders/batch-create-orders-v2.md) · [Immutable capture](../../raw/sources/SRC-0107-kalshi-batch-create-orders-v2.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

What does a batch creation response establish about each submitted order?

## Findings and Important Claims

- [CLM-0327] Batch order creation processes entries sequentially in request order without atomicity. A 201 response can contain individual errors in place of order IDs. [SRC-0107, lines 15, 80–90, 166–177]
- [CLM-0328] Some validation failures reject the whole batch before submission. A timeout or unavailable error on an individual entry leaves its placement uncertain. [SRC-0107, lines 15, 86–90]

## Limitations

Some preliminary checks reject the whole batch. Timeouts and service failures can leave an individual order's placement uncertain [SRC-0107, lines 83–90].

## Related Evidence and Conflicts

The error guide also distinguishes rejection of the whole batch from failure within the response for an individual order. A success status for the batch cannot establish that all orders executed. [SRC-0131, lines 165–182]

## Relevance to Invariant and Open Questions

Invariant can assess partial acceptance across related orders. Each uncertain entry needs separate evidence before its exposure can be established.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
