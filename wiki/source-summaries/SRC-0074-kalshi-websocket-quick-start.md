---
page_id: SOURCE-SUMMARY-0073
title: Kalshi WebSocket Quick Start
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0074
sources:
- SRC-0074
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi WebSocket Quick Start

## Citation

SRC-0074 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/getting_started/quick_start_websockets.md) · [Immutable capture](../../raw/sources/SRC-0074-kalshi-websocket-quick-start.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0265] Kalshi sends a WebSocket Ping after 10 seconds without outgoing data, and each data message restarts that timer. [SRC-0074, Connection Keep-Alive, lines 188–196]
- [CLM-0266] Kalshi subscriptions and sid do not carry over after disconnect. A specified 1008 close says a delivery has waited 15 seconds. [SRC-0074, Connection Lifecycle and Disconnects, lines 246–261]

## Limitations

- No Ping during healthy data flow is not a loss indicator.
- An isolated subscription can also end while others stay live. Normal 1000 alone does not diagnose why a connection closed.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
