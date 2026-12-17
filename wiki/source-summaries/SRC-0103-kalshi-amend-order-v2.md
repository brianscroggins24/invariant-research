---
page_id: SOURCE-SUMMARY-0102
title: Kalshi Amend Order (V2)
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0103
sources:
- SRC-0103
- SRC-0109
related_pages:
- PLATFORM-0002
tags:
- kalshi
- amend-order-v2
---

# Kalshi Amend Order (V2)

## Citation

SRC-0103 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/orders/amend-order-v2.md) · [Immutable capture](../../raw/sources/SRC-0103-kalshi-amend-order-v2.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How does an amendment affect total order size and queue priority?

## Findings and Important Claims

- [CLM-0317] The Amend Order reference requires both price and count on each amendment. Count includes previous fills plus the desired resting remainder. [SRC-0103, lines 15, 19, 141–147, 174–179]
- [CLM-0318] Changing only expiration or reducing quantity preserves queue priority. Increasing quantity or changing price sends the order to the back of the queue. [SRC-0103, lines 19–20]

## Limitations

Kalshi reports quantities only if the amendment causes a fill or changes the resting size. Average prices and fees appear only for fills [SRC-0103, lines 222–251].

## Related Evidence and Conflicts

The December 10 changelog allows price omission. The reference already requires both price and count, and the changelog gives December 24 as the date for that requirement. Enforcement on December 16 remains unresolved. [SRC-0103, lines 15–20, 141–147, 174–179] [SRC-0109, lines 27–35, 228–238]

## Relevance to Invariant and Open Questions

Invariant can distinguish the requested total from the remaining order size. An omitted remaining count leaves the resting quantity unresolved.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
