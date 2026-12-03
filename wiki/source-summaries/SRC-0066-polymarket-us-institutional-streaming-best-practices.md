---
page_id: SOURCE-SUMMARY-0065
title: Polymarket US Institutional Streaming Best Practices
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0066
sources:
- SRC-0066
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Institutional Streaming Best Practices

## Citation

SRC-0066 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/streaming-endpoints/streaming-best-practices.md) · [Immutable capture](../../raw/sources/SRC-0066-polymarket-us-institutional-streaming-best-practices.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0248] Institutional market data recovers by reconnecting and taking fresh books, unlike instrument-state replay. [SRC-0066, Market Data Streams and Snapshot vs resume, lines 51–77]
- [CLM-0249] Up to three full-universe institutional streams per firm share a pooled limit of 20 concurrent gRPC subscription streams. [SRC-0066, How many streams and Market Data Streams, lines 27–63]

## Limitations

- The five-minute blocked-send termination does not apply to the bidirectional market-data stream. Intermediate states may be lost even where current state is recovered.
- Rate limits are capture-date claims. Multi-leg instruments require intentional symbol selection.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
