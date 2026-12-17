---
page_id: SOURCE-SUMMARY-0081
title: Kalshi Rate Limits and Tiers, December 2026 capture
page_type: source-summary
status: superseded
created_at: '2026-12-03'
updated_at: '2026-12-16'
source_id: SRC-0082
sources:
- SRC-0082
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Rate Limits and Tiers, December 2026 capture

> Historical capture. See [SRC-0132](SRC-0132-kalshi-rate-limits-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

SRC-0082 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/getting_started/rate_limits.md) · [Immutable capture](../../raw/sources/SRC-0082-kalshi-rate-limits-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0281] The December Kalshi guide documents X-RateLimit-* headers on 429s, no Retry-After, omitted headers for public-cacheable endpoints, and IP-first public-request limit handling. [SRC-0082, Unauthenticated Requests, lines 34–36 and Rate Limit Headers, lines 72–102]
- [CLM-0282] Kalshi distinguishes continuous operation token budgets from a tier-dependent concurrent WebSocket-connection cap shared across Predictions and Perps. [SRC-0082, Operation budgets, lines 19–28 and 51–59. WebSocket connection limits and predictions budgets, lines 125–167]

## Limitations

- Some reads omit remaining/reset or use account fallback when signed. Account allocation and runtime may differ.
- Do not infer the user's tier, available headroom or slow-reader behavior from published capacity.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0034](SRC-0034-rate-limits-and-tiers.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
