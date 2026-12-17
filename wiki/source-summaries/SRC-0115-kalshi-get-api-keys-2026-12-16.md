---
page_id: SOURCE-SUMMARY-0114
title: Kalshi Get API Keys, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0115
sources:
- SRC-0115
- SRC-0114
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-api-keys
---

# Kalshi Get API Keys, 2026-12-16 capture

## Citation

SRC-0115 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/api-keys/get-api-keys.md) · [Immutable capture](../../raw/sources/SRC-0115-kalshi-get-api-keys-2026-12-16.md). Previous version [SRC-0044](SRC-0044-get-api-keys.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

What does an authenticated API key listing reveal about account access?

## Findings and Important Claims

- [CLM-0197] The documented successful Get API Keys response requires every returned API-key object to include a scopes array describing scopes granted to that key. [SRC-0115, lines 124–148]
- [CLM-0346] Get API Keys can report a subaccount restriction and a `key_type` derived from the stored public key. The algorithm field is omitted if unknown. [SRC-0115, lines 124–157]

## Limitations

The schema permits omission of an unknown algorithm. The FCM filter describes a 400 error absent from the response list [SRC-0115, lines 79–99, 137–143].

## Related Evidence and Conflicts

The inventory describes keys that already exist. The generation response is the only documented opportunity here to obtain the private key. [SRC-0114, lines 158–175]

## Relevance to Invariant and Open Questions

Invariant can assess which credential attributes an inventory establishes. An absent algorithm leaves the signing method unknown.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
