---
page_id: SOURCE-SUMMARY-0063
title: Polymarket US Drop Copy Stream
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0064
sources:
- SRC-0064
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Drop Copy Stream

## Citation

SRC-0064 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md) · [Immutable capture](../../raw/sources/SRC-0064-polymarket-us-institutional-dropcopy-state.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0245] The institutional instrument-state RPC requires read:instruments but not participant ID or KYC and only sends state transitions, not initial state. [SRC-0064, Instrument State Change Subscription, lines 279–316]
- [CLM-0246] Instrument-state restart may use either an applied resume token or resume time, and the guide says to retain applied tokens even on empty instrument responses. [SRC-0064, Starting and resuming, lines 304–316 and Reconnection Handling, lines 422–456]

## Limitations

- Load current state from ListInstruments. The initial handoff is not documented as atomic.
- This replays state transitions only. No guarantee of perpetual token availability or book replay.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
