---
page_id: SOURCE-SUMMARY-0075
title: Kalshi Get Market Orderbook, December 2026 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0076
sources:
- SRC-0076
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Get Market Orderbook, December 2026 capture

## Citation

SRC-0076 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/api-reference/market/get-market-orderbook.md) · [Immutable capture](../../raw/sources/SRC-0076-kalshi-market-orderbook-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0268] The current Kalshi REST book operation inherits root security: [] with no operation override while 401 and 404 remain listed. [SRC-0076, OpenAPI security line 30, operation lines 62–98 and response schemas lines 160–172]
- [CLM-0269] The Kalshi REST book exposes ascending YES and NO bid ladders. Depth 0 or omitted requests all, and 1–100 asks for that many best levels per side. [SRC-0076, Endpoint prose line 7, depth lines 70–85, fixed-point schema lines 109–159]

## Limitations

- Current declared security aligns with the public Quick Start. The residual response schemas leave response conditions ambiguous, not universally tested.
- The missing/no-book 200-empty prose coexists with a 404 schema. Levels do not guarantee fills.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0041](SRC-0041-get-market-orderbook-v2.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
