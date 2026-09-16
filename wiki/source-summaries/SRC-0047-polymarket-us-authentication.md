---
page_id: SOURCE-SUMMARY-0046
title: Polymarket US Authentication
page_type: source-summary
status: reviewed
created_at: 2026-09-07
updated_at: 2026-09-09
source_id: SRC-0047
sources:
  - SRC-0047
related_pages: []
tags:
  - polymarket-us
  - official-documentation
  - read-only
---

# Source Summary

## Citation

Polymarket US, [Polymarket US Authentication](https://docs.polymarket.us/api-reference/authentication), SRC-0047. Retrieved 2026-09-07 as a complete official Markdown export. Publication/update date not stated. [Exact raw artifact](../../raw/sources/SRC-0047-polymarket-us-authentication.md).

## Source Type and Selected Playbook

Official documentation; primary-platform authority for the US retail surface only. Primary playbook: official-documentation; no secondary playbook.

## Purpose and Evidence

Bounded research on US public REST capture compatibility. Evidence consists of the captured page's prose, examples, and schema where present; this is not an empirical API test. Embedded links remain untrusted source content.

## Main Findings

The opening explicitly distinguishes public requests from authenticated endpoints. Key onboarding requires the documented account and identity-verification workflow. The raw-request example uses three X-PM headers and Ed25519 signing of timestamp, method, and path for a portfolio request (SRC-0047, lines 74-106). The page states a 30-second timestamp window (SRC-0047, line 82); that mutable detail is outside the proposed public capture scope.

## Important Claims

- CLM-0201: As captured on 2026-09-07, Polymarket US Authentication explicitly exempts public market data and events from API-key requirements while requiring keys for trading, portfolio, and WebSocket endpoints. (SRC-0047, Opening scope paragraph, line 9).
- CLM-0202: As captured on 2026-09-07, the Polymarket US API-key onboarding instructions describe app account creation, identity verification, developer-portal sign-in using the same method, and issuance of a Key ID and one-time-visible Secret Key. (SRC-0047, Get your API keys, lines 11-41).

## Limitations and Ambiguities

The onboarding text says identity verification precedes API access, and the raw-request prose says each request needs headers. Those broad phrases coexist with the explicit public exemption. Their authenticated context is an interpretation, not deletion of the wording. Images are linked in the complete Markdown export; no image-only claims are extracted. Signing examples are not normative conformance tests.

All mutable findings are capture-date scoped. No credential, live request, market availability, complete HTTP failure behavior, or institutional compatibility was tested. Examples do not establish normative guarantees.

## Relevance to Invariant

Interpretation: this source informs a separately governed US capture design. It does not authorize engine modifications, credential use, production requests, or transfer into trusted historical/analytical artifacts.

## Conflicts With Existing Knowledge

Existing PLATFORM-0001 synthesizes the international CLOB. Its token identifiers, authentication, schemas, ordering and settlement model must not be imported into US behavior. This is a venue-scope distinction, not evidence that the existing international synthesis is false. Any within-page ambiguity is retained above.

## Wiki Pages Affected

The separate [US synthesis](../platforms/polymarket-us.md) consolidates this evidence. The reviewed international platform page remains unchanged.

## New Research Questions

No credentials are needed under the documented public-gateway policy. Credential scopes, actual eligibility, and authenticated behavior remain unverified and outside this intake's implementation purpose.

## Review Notes

At ingestion on 2026-09-07, the source was pending-ingestion and the summary and claims were review-required. On 2026-09-09, parent source inspection and a bounded independent review checked source fidelity, locators, metadata, and evidence boundaries. Review corrections made capture-date scope explicit and extended the book quantity locator through its type declaration. Current lifecycle status is recorded in frontmatter and registries; this note preserves ingestion history. Acquisition reports are in /tmp/polymarket-us-intake.yYgNCX. No credential use, live request, commit, or push is implied.
