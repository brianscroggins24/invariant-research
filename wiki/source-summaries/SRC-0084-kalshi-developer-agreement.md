---
page_id: SOURCE-SUMMARY-0083
title: Kalshi Developer Agreement v1.1
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-16'
source_id: SRC-0084
sources:
- SRC-0084
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Developer Agreement v1.1

## Citation

SRC-0084 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://assets.kalshi.com/Kalshi-Developer-Agreement.pdf) · [Immutable capture](../../raw/sources/SRC-0084-kalshi-developer-agreement.pdf).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

The agreement sets limits on member use of the API and describes the responsibilities of application operators.

## Main Findings and Important Claims

- [CLM-0285] Kalshi Developer Agreement v1.1 limits API access and collecting, caching, aggregating or storing API data to facilitating the member's own Kalshi trading. [SRC-0084, Sections 1, 3 and 3.1, PDF pages 1–2 and section 4.1, PDF page 2]
- [CLM-0286] Kalshi Developer Agreement v1.1 requires prior written authorization to share API-accessed data or content with third parties. [SRC-0084, Section 3.1, PDF pages 1–2 and sections 6.4, 7 and 8, PDF page 4]

- Section 3.5 prohibits API access to monitor the availability, performance or functionality of Kalshi services and for benchmarking or competitive purposes. Section 4.3 separately directs users to monitor their own applications and describes bounded retries with exponential backoff. Section 5 bars attempts to circumvent API limits. [SRC-0084, §§3.5, 4.3 and 5, PDF pp. 2–3]

## Limitations

- No specific private archive, field exception, post-close replay, research dataset or unauthenticated-access exception is stated.
- No hosted-model or excerpt exception is stated. A negotiated agreement and applicable account/purpose still need checking.

## Relevance to Invariant

A research design should identify which service a proposed measurement evaluates and confirm its purpose against the applicable agreement. General retry guidance alone gives no assurance that repeating an order request is safe.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
