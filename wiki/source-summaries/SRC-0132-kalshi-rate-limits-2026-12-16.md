---
page_id: SOURCE-SUMMARY-0131
title: Kalshi Rate Limits and Tiers, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0132
sources:
- SRC-0132
- SRC-0135
related_pages:
- PLATFORM-0002
tags:
- kalshi
- rate-limits
---

# Kalshi Rate Limits and Tiers, 2026-12-16 capture

## Citation

SRC-0132 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/rate_limits.md) · [Immutable capture](../../raw/sources/SRC-0132-kalshi-rate-limits-2026-12-16.md). Previous version [SRC-0082](SRC-0082-kalshi-rate-limits-2026-12-03.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do Predictions REST and FIX requests share rate limits across routes and shards?

## Findings and Important Claims

- [CLM-0281] Rate-limited requests return 429 with `X-RateLimit-*` headers and omit Retry-After. Public requests use the IP budget first. Publicly cacheable responses omit rate headers. [SRC-0132, lines 80–110]
- [CLM-0282] Kalshi distinguishes continuous operation token budgets from a tier-dependent concurrent WebSocket-connection cap shared across Predictions and Perps. [SRC-0132, lines 17–36, 61–67, 133–147]
- [CLM-0387] Individual Predictions REST order writes bill the selected positive shard, the unscoped budget for shard 0, or every shard for automatic routing. Batch creates and cancels bill per order against the unscoped budget. [SRC-0132, lines 50–59]
- [CLM-0388] The shared per-user WebSocket limit is 200 for Basic through Expert, 500 for Premier, 750 for Paragon, 1,000 for Prime and 2,000 for Prestige. [SRC-0132, lines 133–147]
- [CLM-0389] Balance reads use a separate bucket without bursts, allowing one request per second for Basic and Advanced or five per second for higher tiers. [SRC-0132, lines 46–48]

## Limitations

Budget headers can be missing or delayed. A 429 can arise from another limit even when the reported bucket admitted the request [SRC-0132, lines 101–110].

## Related Evidence and Conflicts

The December 16 tier table lists a Prestige cap of 2,000 concurrent connections. The same WebSocket handshake 429 can indicate either the concurrent limit or attempts to open connections too quickly. [SRC-0132, lines 133–147] [SRC-0135, lines 20–23]

## Relevance to Invariant and Open Questions

Invariant can interpret capacity evidence by request type and route. A single response leaves concurrent consumption and the reason for some rejections uncertain.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
