---
page_id: SOURCE-SUMMARY-0126
title: Kalshi Market & Event Lifecycle, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0127
sources:
- SRC-0127
- SRC-0128
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-and-event-lifecycle
---

# Kalshi Market & Event Lifecycle, 2026-12-16 capture

## Citation

SRC-0127 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/websockets/market-and-event-lifecycle.md) · [Immutable capture](../../raw/sources/SRC-0127-kalshi-market-and-event-lifecycle-2026-12-16.md). Previous version [SRC-0071](SRC-0071-kalshi-market-and-event-lifecycle-channel.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the channel documentation and AsyncAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

Which lifecycle notifications can establish that an entire event has settled?

## Findings and Important Claims

- [CLM-0260] The `market_lifecycle_v2` channel carries regular market state events and event creation and finalization. It excludes KXMVE and KXRFQ and has no `market_ticker` filter. [SRC-0127, lines 15–24]
- [CLM-0261] The `metadata_updated` schema exposes optional `strike_type`, `floor_strike`, `cap_strike`, `custom_strike` and `yes_sub_title` on the identified market. [SRC-0127, lines 692–741]
- [CLM-0262] A `milestone_updated` message supplies the milestone ID, Unix-microsecond revision and complete public milestone object after a public field changes. [SRC-0127, lines 957–997]
- [CLM-0369] Validated subscription updates and repeated subscriptions to `market_lifecycle_v2` can return ok without changing coverage. [SRC-0127, lines 17–22]
- [CLM-0370] The `event_finalized` payload names the event and reports `finalized_ts` in Unix seconds, equal to the last market’s `settled_ts`. [SRC-0127, lines 1222–1266]

## Limitations

The channel excludes multivariate and cover markets. Valid subscription updates can return `ok` without changing coverage, and ticker filters are unsupported [SRC-0127, lines 17–24].

## Related Evidence and Conflicts

An event search for settled status can match a single child. The event_finalized message requires completion of all covered markets. [SRC-0128, lines 91–101, 141–143]

## Relevance to Invariant and Open Questions

Invariant can identify event completion evidence for covered markets. Silence on this channel leaves the excluded markets' lifecycle states unresolved.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
