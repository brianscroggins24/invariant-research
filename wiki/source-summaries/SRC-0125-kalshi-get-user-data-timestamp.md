---
page_id: SOURCE-SUMMARY-0124
title: Kalshi Get User Data Timestamp
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0125
sources:
- SRC-0125
- SRC-0121
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-user-data-timestamp
---

# Kalshi Get User Data Timestamp

## Citation

SRC-0125 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/exchange/get-user-data-timestamp.md) · [Immutable capture](../../raw/sources/SRC-0125-kalshi-get-user-data-timestamp.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How closely does the user data timestamp describe portfolio freshness?

## Findings and Important Claims

- [CLM-0365] Get User Data Timestamp provides an approximate `as_of_time` for balance, order, fill and position data. [SRC-0125, lines 15, 71–76, 89–97]

## Limitations

The description calls the time the last validation, while the schema calls it the last update. The guide characterizes freshness as approximate [SRC-0125, line 15 and lines 71–97].

## Related Evidence and Conflicts

A separate order read may still show prior state or briefly return 404. The timestamp does not resolve the outcome of an individual request. [SRC-0121, line 15]

## Relevance to Invariant and Open Questions

Invariant can treat the timestamp as a freshness indicator. It cannot establish a common snapshot across balances, orders, fills and positions.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
