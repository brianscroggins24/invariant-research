---
page_id: SOURCE-SUMMARY-0125
title: Kalshi Maintenance and Pauses
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0126
sources:
- SRC-0126
- SRC-0121
related_pages:
- PLATFORM-0002
tags:
- kalshi
- maintenance-and-pauses
---

# Kalshi Maintenance and Pauses

## Citation

SRC-0126 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/maintenance_and_pauses.md) · [Immutable capture](../../raw/sources/SRC-0126-kalshi-maintenance-and-pauses.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

Which order actions remain available during trading and exchange pauses?

## Findings and Important Claims

- [CLM-0366] Scheduled Thursday maintenance normally pauses trading from 3 to 5 a.m. ET. Cancellation and decreases remain possible in a trading pause and are blocked in a full exchange pause. [SRC-0126, lines 17–21, 27–37]
- [CLM-0367] An unsuccessful status check for a nonzero shard can yield all-false flags even in a successful HTTP 200 exchange status response. [SRC-0126, lines 39–44]
- [CLM-0368] Orders remain resting through pauses by default. Selecting `cancel_order_on_pause` at creation requests automatic cancellation at the start of either type of pause. [SRC-0126, lines 46–58]

## Limitations

A failed shard check can yield false status flags even when the HTTP request succeeds [SRC-0126, lines 39–44].

## Related Evidence and Conflicts

The order schema describes cancel_order_on_pause while current order reads omit it. The absence of a returned setting leaves the original choice unknown. [SRC-0121, lines 261–266]

## Relevance to Invariant and Open Questions

Invariant can distinguish the documented pause types when assessing order persistence. A false flag alone leaves the cause and scope of an interruption uncertain.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
