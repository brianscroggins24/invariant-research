---
page_id: SOURCE-SUMMARY-0088
title: Polymarket US Get Market by Slug
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0089
sources:
- SRC-0089
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Get Market by Slug

## Citation

SRC-0089 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/api-reference/markets/get-market-by-slug.md) · [Immutable capture](../../raw/sources/SRC-0089-polymarket-us-get-market-by-slug.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0293] Retail Get Market by Slug exposes title, subtitle, description, status, automated-crypto assetPriceTerms and a short computed rulesDisclaimer. [SRC-0089, Market fields, lines 96–99, 165–197, 279–291]
- [CLM-0294] Retail Get Market by Slug includes nullable orderPriceMinTickSize, minimumTradeQty and feeCoefficient. [SRC-0089, Market fields, lines 126–130, 213–217, 247–253]

## Limitations

- ep3Status is deprecated. Disclaimer is not full terms, and assetPriceTerms is nullable outside the documented families. No change frequency or notifications.
- Minimum quantity in contracts is not alone a complete increment policy. Missing values do not justify defaults.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
