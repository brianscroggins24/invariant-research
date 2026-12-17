---
page_id: SOURCE-SUMMARY-0123
title: Kalshi Get Settlements
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0124
sources:
- SRC-0124
- SRC-0129
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-settlements
---

# Kalshi Get Settlements

## Citation

SRC-0124 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/portfolio/get-settlements.md) · [Immutable capture](../../raw/sources/SRC-0124-kalshi-get-settlements.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How does Kalshi report settlement values, revenue and payout precision for direct members?

## Findings and Important Claims

- [CLM-0362] The settlement endpoint covers direct members’ live settlement records. Archived positions have a different schema. [SRC-0124, lines 15–17, 80–89]
- [CLM-0363] Revenue in `revenue_dollars` is the position payout after any settlement rounding fee. Deprecated revenue and value fields round down to whole cents. [SRC-0124, lines 245–258, 267–282]
- [CLM-0364] The per-YES-contract `value_dollars` is omitted when there is no recorded settlement value. A recorded zero is distinct. [SRC-0124, lines 267–282]

## Limitations

The endpoint names `read::mcp_portfolio` while the shared OAuth description names `read::compliance_partner` and omits settlements from its list. The schema also calls `revenue_dollars` optional for compatibility despite describing it as always returned [SRC-0124, lines 85–89, 112–116, 251–258, 354–361].

## Related Evidence and Conflicts

A recorded payout can exceed the increase in cash at settlement because earlier collateral credits count toward that payout. [SRC-0129, lines 33–35]

## Relevance to Invariant and Open Questions

Invariant can distinguish recorded settlement value from reported revenue. The applicable delegated access scope needs clarification.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
