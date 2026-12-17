---
page_id: SOURCE-SUMMARY-0116
title: Kalshi Get Event, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0117
sources:
- SRC-0117
- SRC-0119
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-event
---

# Kalshi Get Event, 2026-12-16 capture

## Citation

SRC-0117 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/events/get-event.md) · [Immutable capture](../../raw/sources/SRC-0117-kalshi-get-event-2026-12-16.md). Previous version [SRC-0020](SRC-0020-get-event.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

What does an event lookup reveal about its markets, netting and fee overrides?

## Findings and Important Claims

- [CLM-0082] An event is a real-world occurrence that can contain one or more markets, and `with_nested_markets=true` nests those markets in the event response. [SRC-0117, lines 15–17, 107–114]
- [CLM-0083] The EventData schema exposes `event_ticker`, `series_ticker`, `collateral_return_type`, `mutually_exclusive`, `settlement_sources`, `fee_type_override`, and `fee_multiplier_override`. [SRC-0117, lines 156–200, 237–263]
- [CLM-0348] An event remains retrievable after the historical cutoff, but the event response excludes child markets settled before that cutoff. [SRC-0117, lines 15–17, 84–88, 107–114]
- [CLM-0349] A true `mutually_exclusive` flag denotes MECNET and at most one YES resolution. False covers both DIRECNET and an empty collateral-return type. [SRC-0117, lines 179–200]
- [CLM-0350] Collateral-return netting applies within an event and requires enablement for the account or subtrader. [SRC-0117, lines 179–188]

## Limitations

An event can remain accessible after older settled markets disappear from its nested results. A false `mutually_exclusive` flag still permits directional netting [SRC-0117, lines 84–118, 179–200].

## Related Evidence and Conflicts

Get Event suggests bounding child market results by using the markets endpoint with an event ticker, limit and cursor. Get Markets states that an event ticker alone ignores limit and returns an empty cursor. A bounded first page is therefore uncertain. [SRC-0117, lines 97–105] [SRC-0119, lines 30–36]

## Relevance to Invariant and Open Questions

Invariant can assess the event's stated collateral terms. Historical membership and a particular account's netting eligibility each need separate evidence.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
