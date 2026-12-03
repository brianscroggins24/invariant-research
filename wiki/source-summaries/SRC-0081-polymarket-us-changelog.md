---
page_id: SOURCE-SUMMARY-0080
title: Polymarket US API Changelog
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0081
sources:
- SRC-0081
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US API Changelog

## Citation

SRC-0081 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/changelog.md) · [Immutable capture](../../raw/sources/SRC-0081-polymarket-us-changelog.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0278] The December 3 changelog maps retail slugs to institutional instrument IDs for the named ASTATC migration and retains existing ATC instruments until their settlement. [SRC-0081, December 3 ASTATC entry, lines 14–46]
- [CLM-0279] Polymarket US announced event lists would include only primary markets when available from October 15 while detail routes retain full event composition. [SRC-0081, Primary markets on event lists, lines 229–241]
- [CLM-0280] The retail price-precision correction says excessive price decimals are rejected while excessive quantity decimals may still be truncated. [SRC-0081, Price precision and oversized values, lines 126–131]

## Limitations

- Not a universal numeric retail ID crosswalk, historical group query, or evidence of deployed behavior.
- Events without a primary market retain eligible markets. A list is not a full membership snapshot.
- Validate instrument-specific steps. The Orders v2 entry at lines 58–69 describes separate routes. Do not transfer v2 semantics to existing routes.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
