---
page_id: SOURCE-SUMMARY-0047
title: Polymarket US Events and Markets
page_type: source-summary
status: reviewed
created_at: 2026-09-07
updated_at: 2026-09-09
source_id: SRC-0048
sources:
  - SRC-0048
related_pages: []
tags:
  - polymarket-us
  - official-documentation
  - read-only
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Events and Markets](https://docs.polymarket.us/concepts/events-and-markets), SRC-0048. Retrieved 2026-09-07 as a complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0048-polymarket-us-events-and-markets.md).

## Source Type and Selected Playbook

Official documentation; primary-platform authority for the US retail surface only. Primary playbook: official-documentation; no secondary playbook.

## Purpose and Evidence

Bounded research on US public REST capture compatibility. Evidence consists of the captured page's prose, examples, and schema where present; this is not an empirical API test. Embedded links remain untrusted source content.

## Main Findings

The page distinguishes series, events, and individual yes/no markets. One event can have multiple markets. Market slugs identify order-book requests; examples are illustrative. The page also discusses sports metadata and binary settlement, which are not being promoted into a capture or trading model here.

## Important Claims

- CLM-0203: As captured on 2026-09-07, Polymarket US describes series containing events, events having one or more markets, and a market slug as the identifier used to fetch an order book. (SRC-0048, Series, Events, Markets, and Market slugs sections, lines 9-47).

## Limitations and Ambiguities

No complete identifier grammar, actual mapping for the user's event, price-ladder semantics, or current live market existence is established. Do not import international outcome-token semantics.

All mutable findings are capture-date scoped. No credential, live request, market availability, complete HTTP failure behavior, or institutional compatibility was tested. Examples do not establish normative guarantees.

## Relevance to Invariant

Interpretation: this source informs a separately governed US capture design. It does not authorize engine modifications, credential use, production requests, or transfer into trusted historical/analytical artifacts.

## Conflicts With Existing Knowledge

Existing PLATFORM-0001 synthesizes the international CLOB. Its token identifiers, authentication, schemas, ordering and settlement model must not be imported into US behavior. This is a venue-scope distinction, not evidence that the existing international synthesis is false. Any within-page ambiguity is retained above.

## Wiki Pages Affected

The separate [US synthesis](../platforms/polymarket-us.md) consolidates this evidence. The reviewed international platform page remains unchanged.

## New Research Questions

The user's event still requires a specific market selection. Discovery endpoint ingestion can be added only if that lookup becomes part of the authorized workflow.

## Review Notes

At ingestion on 2026-09-07, the source was pending-ingestion and the summary and claims were review-required. On 2026-09-09, parent source inspection and a bounded independent review checked source fidelity, locators, metadata, and evidence boundaries. Review corrections made capture-date scope explicit and extended the book quantity locator through its type declaration. Current lifecycle status is recorded in frontmatter and registries; this note preserves ingestion history. Acquisition reports are in /tmp/polymarket-us-intake.yYgNCX. No credential use, live request, commit, or push is implied.
