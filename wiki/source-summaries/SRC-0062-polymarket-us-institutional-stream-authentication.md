---
page_id: SOURCE-SUMMARY-0061
title: Polymarket US Institutional Streaming Authentication
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0062
sources:
- SRC-0062
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Institutional Streaming Authentication

## Citation

SRC-0062 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/streaming-endpoints/authentication.md) · [Immutable capture](../../raw/sources/SRC-0062-polymarket-us-institutional-stream-authentication.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0242] Institutional gRPC authentication uses separate preproduction and production Auth0 domains and provisioned private-key JWT exchange for an access token. [SRC-0062, Authentication Configuration and Steps 1–3, lines 34–121]
- [CLM-0243] Both institutional market data RPCs require read:marketdata. [SRC-0062, Streaming Scopes, lines 214–229]

## Limitations

- This is not retail request signing or actual account entitlement.
- State streams use their own scope. Permission to use data is not implied by OAuth scope.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
