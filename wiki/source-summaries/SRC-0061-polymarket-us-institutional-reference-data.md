---
page_id: SOURCE-SUMMARY-0060
title: Polymarket US Institutional Reference Data
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0061
sources:
- SRC-0061
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Institutional Reference Data

## Citation

SRC-0061 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/data-guide/reference-data.md) · [Immutable capture](../../raw/sources/SRC-0061-polymarket-us-institutional-reference-data.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0239] Institutional reference REST uses read:instruments and List Instruments exposes symbol, current state and instrument-specific data, distinct from server-level metadata. [SRC-0061, Reference Data, lines 11–45 and 126–182]
- [CLM-0240] The reference example shows instrument description, metadata.instrument_rules and event display/question fields as separate from trading state. [SRC-0061, List Instruments example, lines 45–122]
- [CLM-0241] Reference Data describes reference changes qualitatively as infrequent and recommends refresh. [SRC-0061, Updated Metadata and Best Practices, lines 214–269]

## Limitations

- Reference access does not establish market history, permissions or license.
- The example distinguishes metadata.event_id from eventAttributes.eventId. Neither the sample nor a naming resemblance proves a retail crosswalk.
- No field-specific frequency, notification contract or recoverable version history.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
