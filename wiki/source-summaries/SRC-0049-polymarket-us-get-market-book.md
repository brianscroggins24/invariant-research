---
page_id: SOURCE-SUMMARY-0048
title: Polymarket US Get Market Book
page_type: source-summary
status: superseded
created_at: 2026-09-07
updated_at: 2026-09-09
source_id: SRC-0049
sources:
  - SRC-0049
related_pages: []
tags:
  - polymarket-us
  - official-documentation
  - read-only
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Get Market Book](https://docs.polymarket.us/api-reference/markets/get-market-book), SRC-0049. Retrieved 2026-09-07 as a complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0049-polymarket-us-get-market-book.md).

## Source Type and Selected Playbook

Official documentation; primary-platform authority for the US retail surface only. Primary playbook: official-documentation; no secondary playbook.

## Purpose and Evidence

Bounded research on US public REST capture compatibility. Evidence consists of the captured page's prose, examples, and schema where present; this is not an empirical API test. Embedded links remain untrusted source content.

## Main Findings

The page supplies the public production GET operation, path parameter, response structure and referenced schemas. Quantity is a string. Amount.value is declared a decimal string with required currency, but its numeric example conflicts with that declaration. transactTime is a date-time string; the page does not establish freshness or atomicity. MarketStats includes a deprecated lastPriceSample; settlement descriptions are retained as source content, not adopted for capture interpretation.

## Important Claims

- CLM-0204: As captured on 2026-09-07, the Polymarket US Get Market Book OpenAPI declares a production server at https://gateway.polymarket.us, empty global security, and GET /v1/markets/{slug}/book with a required string slug path parameter. (SRC-0049, OpenAPI server, security, operation and parameters, lines 13-40).
- CLM-0205: As captured on 2026-09-07, the Get Market Book response schema defines marketData with marketSlug, bids, offers, state, stats, and transactTime; book entries define px and string qty. (SRC-0049, GetMarketBookResponse, MarketData and BookEntry schemas, lines 58-92).
- CLM-0206: As captured on 2026-09-07, the Amount schema requires value and currency, declares value as a decimal-formatted string, but supplies an unquoted numeric example of 123.45. (SRC-0049, Amount schema, lines 177-191).
- CLM-0207: As captured on 2026-09-07, the Get Market Book operation documents HTTP 200 with a JSON response schema and HTTP 404 and 500 with empty JSON schemas. (SRC-0049, Responses, lines 41-57).

## Limitations and Ambiguities

Only Amount has an explicit required list; response, marketData, BookEntry and their other properties are not explicitly required. No complete decimal grammar, currency allowlist, quantity precision, array order, tie semantics, duplicate handling, null/empty economic meaning, side-to-outcome mapping or synchronization guarantee is established. OpenAPI info.version 1.0.0 is not a publication date.

All mutable findings are capture-date scoped. No credential, live request, market availability, complete HTTP failure behavior, or institutional compatibility was tested. Examples do not establish normative guarantees.

## Relevance to Invariant

Interpretation: this source informs a separately governed US capture design. It does not authorize engine modifications, credential use, production requests, or transfer into trusted historical/analytical artifacts.

## Conflicts With Existing Knowledge

Existing PLATFORM-0001 synthesizes the international CLOB. Its token identifiers, authentication, schemas, ordering and settlement model must not be imported into US behavior. This is a venue-scope distinction, not evidence that the existing international synthesis is false. Any within-page ambiguity is retained above.

## Wiki Pages Affected

The separate [US synthesis](../platforms/polymarket-us.md) consolidates this evidence. The reviewed international platform page remains unchanged.

## New Research Questions

A future contract must distinguish local required-field and lexical restrictions from venue guarantees. Preserve native fields and received order without inventing semantics. A live response may inform later evidence but cannot silently override this schema/example discrepancy.

## Review Notes

At ingestion on 2026-09-07, the source was pending-ingestion and the summary and claims were review-required. On 2026-09-09, parent source inspection and a bounded independent review checked source fidelity, locators, metadata, and evidence boundaries. Review corrections made capture-date scope explicit and extended the book quantity locator through its type declaration. Current lifecycle status is recorded in frontmatter and registries; this note preserves ingestion history. Acquisition reports are in /tmp/polymarket-us-intake.yYgNCX. No credential use, live request, commit, or push is implied.
