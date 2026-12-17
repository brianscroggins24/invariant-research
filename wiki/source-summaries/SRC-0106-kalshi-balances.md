---
page_id: SOURCE-SUMMARY-0105
title: Kalshi Balances and Transfers
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0106
sources:
- SRC-0106
- SRC-0097
related_pages:
- PLATFORM-0002
tags:
- kalshi
- balances
---

# Kalshi Balances and Transfers

## Citation

SRC-0106 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/balances.md) · [Immutable capture](../../raw/sources/SRC-0106-kalshi-balances.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

Which balances can fund a Predictions order or a Perps position?

## Findings and Important Claims

- [CLM-0325] For accounts covered by this guide, a Predictions order draws on the chosen subaccount’s cash on the market’s shard. The guide excludes FCM and self-clearing members. [SRC-0106, lines 17–22, 28–34, 53–55]
- [CLM-0326] Inter-shard transfers and transfers between Predictions and Perps use centicents. Transfers between subaccounts use cents. [SRC-0106, lines 38–46]

## Limitations

The cash and margin guidance excludes FCM and self-clearing members [SRC-0106, lines 17–22].

## Related Evidence and Conflicts

A balance across shards can obscure the funds available on the market’s shard. The REST breakdown is conditional. [SRC-0097, lines 15, 153–201] [SRC-0106, lines 17–34]

## Relevance to Invariant and Open Questions

Invariant can distinguish aggregate cash from funds available to a specific order. Assessing funding requires the relevant account, subaccount and market shard.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
