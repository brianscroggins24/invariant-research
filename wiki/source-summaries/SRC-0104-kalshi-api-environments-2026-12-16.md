---
page_id: SOURCE-SUMMARY-0103
title: Kalshi API Environments and Endpoints, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0104
sources:
- SRC-0104
- SRC-0135
related_pages:
- PLATFORM-0002
tags:
- kalshi
- api-environments
---

# Kalshi API Environments and Endpoints, 2026-12-16 capture

## Citation

SRC-0104 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/api_environments.md) · [Immutable capture](../../raw/sources/SRC-0104-kalshi-api-environments-2026-12-16.md). Previous version [SRC-0042](SRC-0042-api-environments-and-endpoints.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

Which hosts and credentials serve each Kalshi environment and WebSocket channel?

## Findings and Important Claims

- [CLM-0190] Demo and production credentials are separate. Each environment accepts its own API keys. [SRC-0104, line 17]
- [CLM-0191] Kalshi labels the external-api REST bases as recommended for production and demo and labels the shared REST bases as also supported for compatibility. [SRC-0104, lines 19–28]
- [CLM-0192] Kalshi states that the request hostname does not change the signature payload and demonstrates signing the full API-root path without the hostname or query string. [SRC-0104, lines 95–117]
- [CLM-0193] Kalshi documents separate recommended and also-supported production and demo WebSocket URLs for the Trade API. [SRC-0104, lines 34–41]
- [CLM-0319] The dedicated user WebSocket hosts serve fill and `user_orders` with the usual authentication, signing path and formats. Other channel names return error 8. [SRC-0104, lines 43–54]

## Limitations

Kalshi describes a latency benefit without measuring it and gives no retirement date for the deprecated `warp-ws` hosts [SRC-0104, lines 43–54].

## Related Evidence and Conflicts

The general connection reference describes authenticated handshakes. For channel coverage use the host-specific table here. [SRC-0135, lines 15–23] [SRC-0104, lines 34–54]

## Relevance to Invariant and Open Questions

Invariant can compare endpoint coverage by environment. Any estimate of latency savings needs measurements for the relevant connection.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
