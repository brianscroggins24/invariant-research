---
page_id: SOURCE-SUMMARY-0071
title: Kalshi Multivariate Market Lifecycle Channel
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0072
sources:
- SRC-0072
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Multivariate Market Lifecycle Channel

## Citation

SRC-0072 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/websockets/multivariate-market-and-event-lifecycle.md) · [Immutable capture](../../raw/sources/SRC-0072-kalshi-multivariate-market-lifecycle-channel.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0263] The multivariate_market_lifecycle channel separately carries multivariate market and event creation and lifecycle notifications without ticker filters. [SRC-0072, Requirements, lines 7–15 and receiveMultivariateEventLifecycle, lines 507–516]

## Limitations

- Authenticated connection, not extra channel authentication. No initial or historical inventory contract.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
