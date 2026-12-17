---
page_id: SOURCE-SUMMARY-0110
title: Kalshi Exchange Sharding
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0111
sources:
- SRC-0111
- SRC-0132
related_pages:
- PLATFORM-0002
tags:
- kalshi
- exchange-sharding
---

# Kalshi Exchange Sharding

## Citation

SRC-0111 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/exchange_sharding.md) · [Immutable capture](../../raw/sources/SRC-0111-kalshi-exchange-sharding.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How does a market's exchange shard affect order routing, funding and request costs?

## Findings and Important Claims

- [CLM-0339] The market’s `exchange_index` identifies its matching shard. An order ID alone cannot select it for automatic routing. [SRC-0111, lines 56–76]
- [CLM-0340] Using an order group from a different exchange shard produces `order_group_not_found`. [SRC-0111, lines 100–110]

## Limitations

The category assignments refer to new events. The guide identifies additional routing latency without giving a bound [SRC-0111, lines 88–98, 102–110].

## Related Evidence and Conflicts

Routing also determines which write budgets a request consumes. Batch rules differ from individual order rules. [SRC-0132, lines 50–59]

## Relevance to Invariant and Open Questions

Invariant can assess evidence for shard-specific balances and order groups. Assigning an older market to a shard requires its own routing information.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
