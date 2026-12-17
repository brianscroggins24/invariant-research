---
page_id: SOURCE-SUMMARY-0113
title: Kalshi Generate API Key, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0114
sources:
- SRC-0114
- SRC-0105
related_pages:
- PLATFORM-0002
tags:
- kalshi
- generate-api-key
---

# Kalshi Generate API Key, 2026-12-16 capture

## Citation

SRC-0114 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/api-keys/generate-api-key.md) · [Immutable capture](../../raw/sources/SRC-0114-kalshi-generate-api-key-2026-12-16.md). Previous version [SRC-0043](SRC-0043-generate-api-key.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

What credentials, restrictions and warnings can API key generation return?

## Findings and Important Claims

- [CLM-0194] Kalshi documents broad read and write API-key scopes plus narrower child scopes, with read granting read endpoints, write granting write endpoints, and each child scope limited to its endpoint group. [SRC-0114, lines 124–132, 201–229]
- [CLM-0195] The Generate API Key schema requires broad read for broad write, allows child scopes without a parent and gives read plus write as the general default when scopes are omitted. [SRC-0114, lines 124–130]
- [CLM-0344] Generate API Key defaults to RSA when `key_type` is omitted. The response requires the key ID and one-time PEM private key, with encoding dependent on the algorithm. [SRC-0114, lines 158–175, 187–200]
- [CLM-0345] A key restricted to one owned subaccount cannot operate on others, transfer between them or create subaccounts. This binding excludes an FCM subtrader binding. [SRC-0114, lines 133–157]

## Limitations

Successful generation can include a warning about missing FCM risk controls, including a missing daily cap for event orders [SRC-0114, lines 176–186].

## Related Evidence and Conflicts

The account interface preselects Ed25519, while an omitted algorithm on this operation selects RSA. The API key guide limits data-only accounts to read access. [SRC-0105, lines 21–48, 254–267] [SRC-0114, lines 124–132, 187–200]

## Relevance to Invariant and Open Questions

Invariant can separate credential issuance from order eligibility. Evidence of applicable risk controls is still needed for a given FCM account.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
