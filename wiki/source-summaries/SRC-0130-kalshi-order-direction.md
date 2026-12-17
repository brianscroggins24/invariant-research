---
page_id: SOURCE-SUMMARY-0129
title: Kalshi Order direction (outcome_side and book_side)
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0130
sources:
- SRC-0130
- SRC-0135
related_pages:
- PLATFORM-0002
tags:
- kalshi
- order-direction
---

# Kalshi Order direction (outcome_side and book_side)

## Citation

SRC-0130 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/order_direction.md) · [Immutable capture](../../raw/sources/SRC-0130-kalshi-order-direction.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

Which price scale applies to each order book side, and how does it relate to order and trade direction?

## Findings and Important Claims

- [CLM-0379] Order and fill direction pairs YES with bid and NO with ask. Direction alone leaves the matching price unchanged. Public trade direction describes the taker. [SRC-0130, lines 17–38, 42–51]
- [CLM-0380] NO levels in WebSocket snapshots and deltas use NO prices by default. With `use_yes_price=true` the same 30-cent NO level is quoted at 70 cents on the YES scale. YES-side prices stay unchanged. [SRC-0130, lines 71–95]
- [CLM-0381] Kalshi plans to change the default to unified YES pricing and later remove `use_yes_price`. Neither step has a specified date. [SRC-0130, lines 97–106]

## Limitations

Kalshi plans to change the default for `use_yes_price` and later remove the flag. Neither step has a stated date [SRC-0130, lines 97–106].

## Related Evidence and Conflicts

The connection reference agrees on the captured default. Applying a second complement to an already unified price would misstate the YES quote. [SRC-0135, lines 351–389] [SRC-0130, lines 71–106]

## Relevance to Invariant and Open Questions

Invariant can compare quoted prices across feeds when the subscription convention is known. Historical NO prices remain ambiguous without that context.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
