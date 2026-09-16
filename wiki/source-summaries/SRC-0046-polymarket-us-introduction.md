---
page_id: SOURCE-SUMMARY-0045
title: Polymarket US API Introduction
page_type: source-summary
status: reviewed
created_at: 2026-09-07
updated_at: 2026-09-09
source_id: SRC-0046
sources:
  - SRC-0046
related_pages: []
tags:
  - polymarket-us
  - official-documentation
  - read-only
---

# Source Summary

## Citation

Polymarket US, [Polymarket US API Introduction](https://docs.polymarket.us/api-reference/introduction), SRC-0046. Retrieved 2026-09-07 as a complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0046-polymarket-us-introduction.md).

## Source Type and Selected Playbook

Official documentation; primary-platform authority for the US retail surface only. Primary playbook: official-documentation; no secondary playbook.

## Purpose and Evidence

Bounded research on US public REST capture compatibility. Evidence consists of the captured page's prose, examples, and schema where present; this is not an empirical API test. Embedded links remain untrusted source content.

## Main Findings

The introduction separates the authenticated trading/account API and public market-data gateway. Public market data explicitly includes order books. Authenticated WebSockets remain separate.

## Important Claims

- CLM-0200: As captured on 2026-09-07, the Polymarket US introduction separates authenticated trading at https://api.polymarket.us from public market data at https://gateway.polymarket.us and explicitly says the public API needs no API key. (SRC-0046, Authenticated API and Public API sections, lines 9-46).

## Limitations and Ambiguities

No staging origin, publication date, schema, ordering, snapshot atomicity, or runtime availability guarantee is supplied. This is not evidence that the user's account is eligible for authenticated access.

All mutable findings are capture-date scoped. No credential, live request, market availability, complete HTTP failure behavior, or institutional compatibility was tested. Examples do not establish normative guarantees.

## Relevance to Invariant

Interpretation: this source informs a separately governed US capture design. It does not authorize engine modifications, credential use, production requests, or transfer into trusted historical/analytical artifacts.

## Conflicts With Existing Knowledge

Existing PLATFORM-0001 synthesizes the international CLOB. Its token identifiers, authentication, schemas, ordering and settlement model must not be imported into US behavior. This is a venue-scope distinction, not evidence that the existing international synthesis is false. Any within-page ambiguity is retained above.

## Wiki Pages Affected

The separate [US synthesis](../platforms/polymarket-us.md) consolidates this evidence. The reviewed international platform page remains unchanged.

## New Research Questions

Exact order-book schema and market identifier are covered by the accompanying sources. Staging availability remains unestablished by this selected page set.

## Review Notes

At ingestion on 2026-09-07, the source was pending-ingestion and the summary and claims were review-required. On 2026-09-09, parent source inspection and a bounded independent review checked source fidelity, locators, metadata, and evidence boundaries. Review corrections made capture-date scope explicit and extended the book quantity locator through its type declaration. Current lifecycle status is recorded in frontmatter and registries; this note preserves ingestion history. Acquisition reports are in /tmp/polymarket-us-intake.yYgNCX. No credential use, live request, commit, or push is implied.
