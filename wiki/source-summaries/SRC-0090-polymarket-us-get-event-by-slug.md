---
page_id: SOURCE-SUMMARY-0089
title: Polymarket US Get Event by Slug
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0090
sources:
- SRC-0090
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Get Event by Slug

## Citation

SRC-0090 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/api-reference/events/get-event-by-slug.md) · [Immutable capture](../../raw/sources/SRC-0090-polymarket-us-get-event-by-slug.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0295] Retail Event by Slug returns event identity plus related markets, series linkage and optional structured marketGroups with parent links for groups=true. [SRC-0090, Operation lines 25–55 and Event schema lines 85–95, 205–209, 238–242, 279–285, 766–794]

## Limitations

- Groups separately list marketIds. The schema does not guarantee exclusive membership, change delivery or historical lookup.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
