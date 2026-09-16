---
page_id: PLATFORM-0003
title: Polymarket US
page_type: platform
status: reviewed
created_at: 2026-09-09
updated_at: 2026-09-09
sources:
  - SRC-0046
  - SRC-0047
  - SRC-0048
  - SRC-0049
related_pages:
  - PLATFORM-0001
tags:
  - polymarket-us
  - public-market-data
  - rest-order-book
---

# Polymarket US

## Scope and Freshness

This page covers the US retail public REST market-data surface documented in SRC-0046 through SRC-0049, captured 2026-09-07. Publication/update dates are not stated. Review date is not a new retrieval date. API details remain mutable; documentary review is not live validation.

Keep this scope distinct from the [international CLOB synthesis](polymarket.md). Do not transfer its outcome-token identifiers, authentication, order-book ordering, settlement, or collateral assumptions into US behavior. This is a research boundary, not a claim that the international documentation is incorrect.

## Access and Environments

- The introduction separates the authenticated API at `https://api.polymarket.us` from public market data at `https://gateway.polymarket.us`. It explicitly exempts the public gateway from API-key requirements and includes order books in that surface. [SRC-0046, CLM-0200]
- Authentication prose explicitly exempts public market data and events, while requiring keys for trading, portfolio, and WebSockets. [SRC-0047, CLM-0201]
- The book operation declares the gateway as a production server, `security: []`, and no operation-level security override. [SRC-0049, CLM-0204]
- This selected evidence set does not establish a staging/demo gateway, environment equivalence, failover safety, actual account eligibility, or successful live access. Absence here is not proof that no staging environment exists.

The authentication page also says identity verification precedes API access in its onboarding instructions, and that each raw request needs headers. Preserve that broad wording alongside the explicit public exemption. Interpretation: those paragraphs describe the authenticated workflow; the introduction and book operation provide more specific support for public book requests. This does not establish optional authentication or authorize a credential fallback. [SRC-0047, lines 9-41 and 72-106; SRC-0046, lines 32-46; SRC-0049, lines 18-40]

API-key onboarding describes app account creation, identity verification, developer-portal sign-in using the same method, and a Key ID plus one-time-visible Secret Key. These instructions neither require creating a key for public capture nor prove the scope of any credential. [SRC-0047, CLM-0202]

## Identifiers and Operation

Events have one or more markets. A market slug identifies an order-book request. An event URL is therefore insufficient to assume a particular market slug or outcome selection; a complete slug grammar is not supplied. [SRC-0048, CLM-0203]

The documented operation is `GET https://gateway.polymarket.us/v1/markets/{slug}/book`, with a required string path parameter. The response list includes HTTP 200 with a JSON schema, 404 for market not found, and 500 for an internal server error. This is not a complete runtime failure catalogue. [SRC-0049, CLM-0204, CLM-0207; lines 18-57]

## Native Response Structure

The response defines `marketData`, containing `marketSlug`, `bids`, `offers`, `state`, `stats`, and `transactTime`. Book entries define `px` and string `qty`; price refers to an Amount with `value` and `currency`. The timestamp is declared a date-time string, not a freshness or synchronization guarantee. [SRC-0049, CLM-0205; lines 58-92 and 176-190]

The response, MarketData, and BookEntry schemas do not list their properties as required. Amount does explicitly require `value` and `currency`. Requiring an identity or a complete ladder before accepting a capture would therefore be a local engineering restriction, not a documentary claim that every successful response includes those fields. [SRC-0049, CLM-0205, CLM-0206; lines 58-92 and 176-190]

Amount.value is declared a string with decimal format and a decimal-string description, but its example is the unquoted number `123.45`. Preserve this schema/example inconsistency. It does not prove that either wire type is always emitted, that both are accepted, or that the decimal format defines a complete lexical grammar. [SRC-0049, CLM-0206; lines 176-190]

## Interpretation and Boundaries for Downstream Use

The following are research interpretations, not implementation authorization:

- A public US capture adapter should be treated as distinct from an international CLOB adapter; merely changing a hostname would not reconcile identifiers and schemas.
- Preserve received native fields, exact numeric representations, and ordering. Do not infer sorting, duplicate aggregation, side-to-outcome mapping, economic meaning of empty arrays, atomicity, freshness, or cross-venue synchronization from this evidence set. [SRC-0049, CLM-0205, CLM-0206]
- A bounded schema-first policy could require decimal strings and reject numeric values while retaining raw evidence. That is a proposed engineering policy under uncertainty, not resolution of the example discrepancy. Any broader wire-type support requires an explicit contract.
- Local required-field, identifier, numeric grammar, currency, size, timeout, and failure policies must be stated as local choices. Public authentication evidence does not authorize account access, orders, trading, or automatic credential fallback.
- A capture is acquisition evidence, not a trusted historical observation, relationship, opportunity, execution decision, or trading permission.

## Remaining Dependencies

For a concrete capture, select the actual market slug and decide the bounded schema/validation policy. Ingest discovery documentation only if a market lookup becomes part of the intended workflow. Runtime availability and actual responses require a separately authorized trial. This page does not activate a milestone or authorize production requests.

## Source Summaries

- [API Introduction](../source-summaries/SRC-0046-polymarket-us-introduction.md): CLM-0200.
- [Authentication](../source-summaries/SRC-0047-polymarket-us-authentication.md): CLM-0201–0202.
- [Events and Markets](../source-summaries/SRC-0048-polymarket-us-events-and-markets.md): CLM-0203.
- [Get Market Book](../source-summaries/SRC-0049-polymarket-us-get-market-book.md): CLM-0204–0207.
