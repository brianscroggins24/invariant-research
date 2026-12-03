---
page_id: SOURCE-SUMMARY-0079
title: Polymarket US Retail WebSocket Overview
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0080
sources:
- SRC-0080
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Retail WebSocket Overview

## Citation

SRC-0080 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/api-reference/websocket/overview.md) · [Immutable capture](../../raw/sources/SRC-0080-polymarket-us-retail-websocket-overview.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0276] The retail WebSocket overview specifies a signed API-key handshake, periodic JSON heartbeats and reconnect with exponential backoff. [SRC-0080, Authentication lines 29–43, Heartbeats and Best Practices lines 92–133]
- [CLM-0277] The retail WebSocket overview uses snake_case subscription fields and numeric market subscription types. [SRC-0080, Message Format and Markets WebSocket, lines 45–77]

## Limitations

- No documented heartbeat cadence, numeric sequence scope, replay cursor or slow-reader policy.
- The dedicated Markets page uses camelCase and string enums. Actual accepted wire format needs testing or venue clarification.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
