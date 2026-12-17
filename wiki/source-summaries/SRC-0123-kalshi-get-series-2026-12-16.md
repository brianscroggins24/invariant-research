---
page_id: SOURCE-SUMMARY-0122
title: Kalshi Get Series, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0123
sources:
- SRC-0123
- SRC-0116
- SRC-0102
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-series
---

# Kalshi Get Series, 2026-12-16 capture

## Citation

SRC-0123 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/market/get-series.md) · [Immutable capture](../../raw/sources/SRC-0123-kalshi-get-series-2026-12-16.md). Previous version [SRC-0019](SRC-0019-get-series.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

What does a series record establish about recurring events, settlement sources and contract terms?

## Findings and Important Claims

- [CLM-0080] A series is a template for recurring events and defines the structure, settlement sources, and metadata applied to each recurring event instance. [SRC-0123, line 15]
- [CLM-0081] The Series schema includes `ticker`, `frequency`, `title`, `category`, `tags`, `settlement_sources`, `contract_url`, `contract_terms_url`, `fee_type`, `fee_multiplier`, `volume_fp`, and `last_updated_ts`. [SRC-0123, lines 115–156, 165–224]
- [CLM-0360] The series `contract_url` links to the original filing and `contract_terms_url` links to current terms. [SRC-0123, lines 165–183]
- [CLM-0361] Get Series describes `quadratic_with_combo_maker_fees` with a maker multiplier of 0.5 compared with 0.25 for `quadratic_with_maker_fees`. [SRC-0123, lines 189–207]

## Limitations

Frequency can be free text, including one-off issuance. The record points to separate documents for determination methodology and full fees [SRC-0123, lines 135–139, 171–183, 193–201].

## Related Evidence and Conflicts

Event-level overrides can change the effective fee. The July schedule is a dated comparison point for series multipliers. [SRC-0116, lines 15–17] [SRC-0102, PDF pp. 2, 6–11]

## Relevance to Invariant and Open Questions

Invariant can use the series record to locate the relevant terms. The frequency label alone cannot establish future listing dates.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
