---
page_id: SOURCE-SUMMARY-0104
title: Kalshi API Keys, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0105
sources:
- SRC-0105
- SRC-0114
related_pages:
- PLATFORM-0002
tags:
- kalshi
- api-keys
---

# Kalshi API Keys, 2026-12-16 capture

## Citation

SRC-0105 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/api_keys.md) · [Immutable capture](../../raw/sources/SRC-0105-kalshi-api-keys-2026-12-16.md). Previous version [SRC-0040](SRC-0040-kalshi-api-keys-authentication.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How does Kalshi verify signed requests and apply API key scopes?

## Findings and Important Claims

- [CLM-0171] Kalshi documents that its API-key process is the same for demo and production environments. [SRC-0105, lines 17–19]
- [CLM-0173] Kalshi says it does not store the generated private key and that the user cannot retrieve it after closing the generation page. [SRC-0105, lines 62–70]
- [CLM-0175] The documented request-authentication headers are `KALSHI-ACCESS-KEY` carrying the Key ID, `KALSHI-ACCESS-TIMESTAMP` carrying the request timestamp in milliseconds, and `KALSHI-ACCESS-SIGNATURE` carrying the private-key-generated signature. [SRC-0105, lines 78–88]
- [CLM-0176] The documented signing message is the timestamp followed by the HTTP method followed by the request path, with query parameters excluded from the signed path. [SRC-0105, lines 88–92]
- [CLM-0177] The Python and JavaScript examples include an RSA branch using RSA-PSS with SHA-256 and digest-length salt, as well as an Ed25519 branch. Both signatures are Base64 encoded. [SRC-0105, lines 118–143, 192–216]
- [CLM-0178] Both captured request examples use HTTP GET and attach the three documented authentication headers to a demo-environment request. [SRC-0105, lines 150–177, 224–252]
- [CLM-0320] The account settings interface preselects Ed25519 and also offers RSA. The PEM header alone cannot always identify the algorithm. [SRC-0105, lines 21–38, 46–48]
- [CLM-0321] For signed requests the timestamp must be within 30 seconds of Kalshi’s clock in either direction. Larger differences produce HTTP 401 with `header_timestamp_expired`. [SRC-0105, lines 78–96]
- [CLM-0322] Kalshi specifies Base64 encoding of an Ed25519 signature over the signing text or RSA-PSS with SHA-256, MGF1-SHA-256 and digest-length salt, according to key type. [SRC-0105, lines 82–92]
- [CLM-0323] Data-only accounts receive read-only keys regardless of requested scopes. For other accounts omitted scopes default to read and write within the account’s permissions. [SRC-0105, lines 254–267, 280–284]
- [CLM-0324] The `write::trade` scope alone permits order writes but does not grant the read access required to list orders, fills or positions. [SRC-0105, lines 258–267, 282]

## Limitations

The scope table covers only listed operations, and `authentication_error` can indicate either a rejected credential or a verification service failure [SRC-0105, lines 280–284, 297–300, 316–318].

## Related Evidence and Conflicts

The account interface preselects Ed25519. A generation request without key_type defaults to RSA. The broad scope default in the API schema has a data-only account exception in this guide. [SRC-0105, lines 21–48, 254–267] [SRC-0114, lines 124–132, 187–200]

## Relevance to Invariant and Open Questions

Invariant can classify authentication failures using HTTP status alongside the error code. A service failure leaves the credential's validity unresolved.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
