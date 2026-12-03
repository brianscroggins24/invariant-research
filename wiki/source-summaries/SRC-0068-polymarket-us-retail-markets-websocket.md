---
page_id: SOURCE-SUMMARY-0067
title: Polymarket US Retail Markets WebSocket
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0068
sources:
- SRC-0068
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Retail Markets WebSocket

## Citation

SRC-0068 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/api-reference/websocket/markets.md) · [Immutable capture](../../raw/sources/SRC-0068-polymarket-us-retail-markets-websocket.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0251] The retail market WebSocket requires an API key and accepts batches of marketSlugs, with a documented cap of 100 per subscription. [SRC-0068, Endpoint and Subscription Types, lines 13–45 and Debouncing, lines 179–200]
- [CLM-0252] Retail full market data shows top levels of buy bids and sell offers sorted best-to-worst, while the Lite subscription publishes price data. [SRC-0068, Full and Lite examples, lines 33–112 and depth lines 202–211]
- [CLM-0253] The retail trade subscription shows individual trade notifications with tradeTime and maker/taker side and intent. [SRC-0068, Trade Subscription, lines 114–149]

## Limitations

- No automatic all-listing or wildcard contract is described.
- The example uses USD price strings, decimal contract quantities, state and transactTime. No sequence, snapshot/delta or history contract is shown.
- The example uses a USD-tagged quantity object. Do not infer notional quantity or complete tape delivery.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
