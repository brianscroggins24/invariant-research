# Log

## 2026-06-22

- Established the initial repository governance layer for `invariant-research`.
- Defined repository scope, provenance rules, review flow, adaptive structure boundaries, and the separation between research knowledge and executable trading logic.
- Initialized registry stubs for sources, pages, and claims.
- Added the source record template.
- Added the source summary template.
- Added the source ingestion process page.
- Registered `PROCESS-0001`.
- Added the process link to `index.md`.
- Updated `AGENTS.md` to recognize process pages and require the canonical ingestion workflow.
- No external research sources have been ingested yet.

## 2026-06-22

- Registered `SRC-0001` for Andrej Karpathy's `LLM Wiki`.
- Captured the immutable raw source in `raw/sources/SRC-0001-karpathy-llm-wiki.md`.
- Registered the SHA-256 hash for the captured source.
- Created `SOURCE-SUMMARY-0001`.
- Registered claims `CLM-0001` through `CLM-0004`.
- Added the source and summary to `index.md`.
- `SRC-0001` remains `pending-ingestion`.
- The source summary and claims remain `review-required`.
- No source-derived knowledge has yet been promoted to reviewed status.

## 2026-06-22

- `SRC-0001` was promoted to `active`.
- `SOURCE-SUMMARY-0001` was promoted to `reviewed`.
- `CLM-0001` through `CLM-0004` were promoted to `reviewed`.
- The first source ingestion is complete.

## 2026-06-23

- The original `SRC-0001` capture was found to have collapsed Markdown formatting.
- `SRC-0001` was retained and marked `superseded`.
- An exact raw Markdown capture was added as `SRC-0002`.
- `SRC-0002` was marked `active`.
- The existing source summary and claims were updated to reference `SRC-0002`.
- `PROCESS-0001` received its missing creation and update dates.
- No substantive source interpretation or claim wording changed.

## 2026-06-23

- Captured the canonical arXiv PDF for `Unravelling the Probabilistic Forest: Arbitrage in Prediction Markets` as `SRC-0003`.
- Ran the parent hash script and registered SHA-256 `9b55dcf818ff6a7d18d102b4711d86b9c49e374994de4ffd77690469a7d0e930`.
- Created `SOURCE-SUMMARY-0002` and candidate claims `CLM-0005` through `CLM-0013`.
- Registered `SRC-0003` as `pending-ingestion` and left the source summary and claims at `review-required`.
- Ran baseline and post-write deterministic validation successfully.
- No synthesis, concept, platform, or strategy pages were created.
- No promotion, commit, or push was performed.
## 2026-06-25

- Captured the authenticated Obsidian Web Clipper Markdown article `The Math Needed for Trading on Polymarket (Complete Roadmap)` as `SRC-0004`.
- Ran the parent hash script and registered the canonical SHA-256 for the copied raw Markdown artifact.
- Created `SOURCE-SUMMARY-0003` and candidate claims `CLM-0014` through `CLM-0023`.
- Registered `SRC-0004` as `pending-ingestion` and left the source summary and claims at `review-required`.
- Added the new source and source-summary entries to `index.md`.
- Ran baseline and post-write deterministic validation successfully.
- No synthesis, concept, platform, or strategy pages were created.
- No promotion, commit, or push was performed.

## 2026-06-27

- Captured the canonical arXiv PDF for `Arbitrage-Free Combinatorial Market Making via Integer Programming` as `SRC-0005`.
- Verified the PDF with `pypdf`, confirmed it is a complete 21-page, text-readable document, and registered the canonical SHA-256 `58170e2db5eae346af6fc198fcdd3b8524ff95f4d0da5bc9370cb8591593180c`.
- Created `SOURCE-SUMMARY-0004` and candidate claims `CLM-0024` through `CLM-0034`.
- Registered `SRC-0005` as `pending-ingestion` and left the source summary and claims at `review-required`.
- Added the new source and source-summary entries to `index.md`.
- No promotion, commit, or push was performed yet.

## 2026-06-27

- Captured the complete Bloomberg Opinion Markdown article `I Built an AI Trading Platform in Six Days. That’s Terrifying` as `SRC-0006`.
- Ran baseline validation, allocated provisional IDs, copied the exact raw Markdown into the canonical raw-source path, and registered the canonical SHA-256 `bf637a6e98afd94e021286762ababfcd64eaaa75ad20b934746e54ea8d4eb234`.
- Created `SOURCE-SUMMARY-0005` and candidate claims `CLM-0035` through `CLM-0044`.
- Registered `SRC-0006` as `pending-ingestion` and left the source summary and claims at `review-required`.
- Added the new source and source-summary entries to `index.md`.
- No promotion, commit, or push was performed.
- No promotion, commit, or push was performed.

## 2026-06-27

- Captured the approved official Polymarket documentation set as `SRC-0007` through `SRC-0018`.
- Copied the exact markdown captures into the canonical raw-source paths and registered their SHA-256 hashes.
- Created `SOURCE-SUMMARY-0006` through `SOURCE-SUMMARY-0017` and candidate claims `CLM-0045` through `CLM-0079`.
- Registered the 12 Polymarket sources as `pending-ingestion` and left the new summaries and claims at `review-required`.
- Added the new source and source-summary entries to `index.md`.
- No promotion, commit, or push was performed.
## 2026-06-27

- Captured the approved minimum official Kalshi documentation set as `SRC-0019` through `SRC-0034`.
- Copied the exact markdown captures into the canonical raw-source paths and registered their SHA-256 hashes.
- Created `SOURCE-SUMMARY-0018` through `SOURCE-SUMMARY-0033` and candidate claims `CLM-0080` through `CLM-0119`.
- Registered the 16 Kalshi sources as `pending-ingestion` and left the new summaries and claims at `review-required`.
- Added the new source and source-summary entries to `index.md`.
- No promotion, commit, or push was performed.
- No promotion, commit, or push was performed.

## 2026-06-28

- Promoted the Phase 2 source layer for `SRC-0003` through `SRC-0034` to active/reviewed status after completed validation and review.
- Promoted source summaries `SOURCE-SUMMARY-0002` through `SOURCE-SUMMARY-0033` to `reviewed`.
- Promoted claims `CLM-0005` through `CLM-0119` to `reviewed`.
- No artifacts were withheld; the completed Phase 2 source layer is ready for synthesis.

## 2026-06-28

- Created synthesis pages `CONCEPT-0001`, `CONCEPT-0002`, `CONCEPT-0003`, `THEORY-0001`, `STRATEGY-0001`, `PLATFORM-0001`, and `PLATFORM-0002` at `review-required`.
- Registered the synthesis pages in `registry/pages.yaml` and added them to `index.md`.
- The synthesis tree preserves source boundaries between primary research, practitioner interpretation, official documentation, and repository-level inference.

## 2026-06-28

- Promoted synthesis pages `CONCEPT-0001`, `CONCEPT-0002`, `CONCEPT-0003`, `THEORY-0001`, `STRATEGY-0001`, `PLATFORM-0001`, and `PLATFORM-0002` to `reviewed`.
- Updated `registry/pages.yaml`, the seven synthesis page frontmatter records, and `index.md` to match the reviewed status.
- No pages were withheld; the Phase 2 synthesis layer passed registry, link, and semantic review checks and is ready for final consistency audit.

## 2026-07-09

- Captured `SRC-0035` as the author-hosted PDF for "Makers and Takers: The Economics of the Kalshi Prediction Market" and verified that the artifact is complete and inspectable.
- Created `SOURCE-SUMMARY-0034` and candidate claims `CLM-0120` through `CLM-0132` at `review-required`.
- Registered `SRC-0035` as `pending-ingestion` and added the new source and source-summary entries to `index.md`.
- No promotion, commit, or push was performed.

## 2026-07-15

- Captured `SRC-0036` as the complete user-provided PDF for "Who Wins and Who Loses in Prediction Markets? Evidence from Polymarket" and verified that the artifact is complete and inspectable.
- Created `SOURCE-SUMMARY-0035` and candidate claims `CLM-0133` through `CLM-0143` at `review-required`.
- Registered `SRC-0036` as `pending-ingestion` and added the new source and source-summary entries to `index.md`.
- `SRC-0036` was ingested from a user-provided complete PDF artifact after SSRN acquisition was blocked in the agent environment. The current artifact, registry, summary, claims, links, and repository validators pass, but the original temporary capture-report file and pre-ID `next_ids.rb --capture-report` output were not preserved. This is documented as a process-proof gap for the source-level ingestion; no source was promoted in this batch.
- No promotion, commit, or push was performed.
- Captured `SRC-0037` as the complete user-provided PDF for "Prediction Market Accuracy: Crowd Wisdom or Informed Minority?" and verified that the artifact is complete and inspectable.
- Copied the exact PDF into the canonical raw-source path and registered its SHA-256 hash.
- Created `SOURCE-SUMMARY-0036` and candidate claims `CLM-0144` through `CLM-0153` at `review-required`.
- Registered `SRC-0037` as `pending-ingestion` and added the new source and source-summary entries to `index.md`.
- Captured `SRC-0038` as the complete user-provided PDF for "Exploring Decentralized Prediction Markets: Accuracy, Skill, and Bias on Polymarket" and verified that the artifact is complete and inspectable.
- Copied the exact PDF into the canonical raw-source path and registered its SHA-256 hash.
- Created `SOURCE-SUMMARY-0037` and candidate claims `CLM-0154` through `CLM-0163` at `review-required`.
- Registered `SRC-0038` as `pending-ingestion` and added the new source and source-summary entries to `index.md`.
- No promotion, commit, or push was performed.
- Captured `SRC-0039` as the complete user-provided PDF for "From Iran to Taylor Swift: Informed Trading in Prediction Markets" and verified that the artifact is complete and inspectable.
- Copied the exact PDF into the canonical raw-source path and registered its SHA-256 hash.
- Created `SOURCE-SUMMARY-0038` and candidate claims `CLM-0164` through `CLM-0170` at `review-required`.
- Registered `SRC-0039` as `pending-ingestion` and added the new source and source-summary entries to `index.md`.
- No promotion, commit, or push was performed.

## 2026-07-17

- Promoted `SRC-0035` through `SRC-0039` from `pending-ingestion` to `active`, promoted `SOURCE-SUMMARY-0034` through `SOURCE-SUMMARY-0038` from `review-required` to `reviewed`, and promoted `CLM-0120` through `CLM-0170` from `review-required` to `reviewed`.
- Updated `registry/sources.yaml`, `registry/pages.yaml`, `registry/claims.yaml`, the five source-summary frontmatter records, and `index.md` to reflect the reviewed source layer.
- `SRC-0036` retains the documented process-proof gap: the original temporary capture-report file and pre-ID `next_ids.rb --capture-report` output were not preserved, even though the current artifact and repository validators pass.
- Created `CONCEPT-0004` / `Market Accuracy and Price Discovery` at `review-required` to synthesize the reviewed Kalshi and Polymarket accuracy and price-discovery evidence from `SRC-0035` through `SRC-0038`.
- Created `CONCEPT-0005` / `Informed Trading and Surveillance` and `STRATEGY-0002` / `Liquidity Provision and Execution Quality` at `review-required` to extend the cross-paper synthesis around anomaly screening, identity limits, maker/taker economics, and execution-quality interpretation.

## 2026-07-17

- Promoted `CONCEPT-0004` / `Market Accuracy and Price Discovery`, `CONCEPT-0005` / `Informed Trading and Surveillance`, and `STRATEGY-0002` / `Liquidity Provision and Execution Quality` to `reviewed` after synthesis review and validation.

## 2026-08-31

- Captured the official Kalshi `API Keys` documentation as `SRC-0040` using the `official-documentation` playbook.
- Copied the exact 6,159-byte Markdown artifact into immutable raw storage and registered SHA-256 `96bb49b6c45f946489a0a207cc93e3987e1e6aa5ca2da5111db17982274fc5a4`.
- Created `SOURCE-SUMMARY-0039` and candidate claims `CLM-0171` through `CLM-0178` at `review-required`.
- Registered `SRC-0040` as `pending-ingestion`. The material informs a bounded authenticated read-only Kalshi `GET` boundary and does not authorize credential use or trading.
- No promotion, commit, or push was performed.
- Captured the refreshed official Kalshi `Get Market Orderbook` page as `SRC-0041`, version 2, superseding candidate `SRC-0022` after review.
- Preserved the exact 6,947-byte artifact and registered SHA-256 `f8d82f48e12694c124d284dade755663799efc27121b45da790118694905eba4`.
- Created `SOURCE-SUMMARY-0040` and candidate claims `CLM-0179` through `CLM-0189` at `review-required`.
- The refresh makes the authenticated GET boundary explicit in the reviewed pipeline and preserves the internal negative-depth inconsistency. No credential use or trading behavior is authorized.
- No promotion, commit, or push was performed.
- Promoted `SRC-0040` and `SRC-0041` to active after independent ingestion review found no blocking issues.
- Promoted `SOURCE-SUMMARY-0039`, `SOURCE-SUMMARY-0040`, and `CLM-0171` through `CLM-0189` to `reviewed`.
- Marked `SRC-0022` and `SOURCE-SUMMARY-0021` superseded by the refreshed source layer while preserving immutable history.
- Updated unchanged reviewed order-book claims and synthesis citations from `SRC-0022` to `SRC-0041`.
- This establishes reviewed prediction-market evidence for authenticated Kalshi order-book `GET` access; it does not authorize credential exposure, writes, orders, execution, risk, or trading.
- No commit or push was performed.
- Reverified the active Polymarket `SRC-0014` endpoint capture on 2026-08-31; the current 5,690-byte artifact was byte-identical and retained SHA-256 `fd98e9bea50208a07d4ea51a8d03e2048cb6cbf4db70149fb17deda8770815f7`, so no duplicate source ID was allocated.
- Refreshed reviewed Polymarket and Kalshi platform provenance metadata and added reciprocal Kalshi authentication synthesis for `SRC-0040` and `CLM-0171` through `CLM-0178`.

## 2026-09-02

- Captured the official Kalshi `API Environments and Endpoints` page as `SRC-0042` under the `official-documentation` playbook.
- Preserved the exact 3,509-byte Markdown artifact with SHA-256 `73509a19902422f651f5b2d540d3e033e7c0633c082486cf364d5429bf631e48`.
- Registered `SRC-0042` as `pending-ingestion` and created `SOURCE-SUMMARY-0041` plus candidate claims `CLM-0190` through `CLM-0193` at `review-required`.
- The source directly addresses environment credential separation, recommended versus compatibility origins, and signed-path host/query exclusion. It does not authorize credentials, failover, writes, or trading.
- No promotion, commit, or push was performed.
- Captured the official Kalshi `Generate API Key` endpoint page as `SRC-0043` under the `official-documentation` playbook.
- Preserved the exact 7,664-byte Markdown artifact with SHA-256 `254c5d2edead92a631d858a27f6e1ae84748a3d83282931b52c9cdb382efdad5`.
- Registered `SRC-0043` as `pending-ingestion` and created `SOURCE-SUMMARY-0042` plus candidate claims `CLM-0194` through `CLM-0196` at `review-required`.
- The source documents read/write and child scopes and warns through its schema that omitted scopes default to broad read/write access. No key-generation call or credential inspection occurred.
- No promotion, commit, or push was performed.
- Captured the official Kalshi `Get API Keys` endpoint page as `SRC-0044` under the `official-documentation` playbook.
- Preserved the exact 6,589-byte Markdown artifact with SHA-256 `ed7016715ea3978bcf6cf7dc94b0542c88b37d16e1c52bfc652a6a875b5fe82e`.
- Registered `SRC-0044` as `pending-ingestion` and created `SOURCE-SUMMARY-0043` plus candidate claim `CLM-0197` at `review-required`.
- The documented response exposes granted scope labels for returned keys, but no authenticated request or credential inspection was performed and runtime enforcement remains unverified.
- No promotion, commit, or push was performed.
- Captured the official Kalshi `Quick Start: Market Data` guide as `SRC-0045` under the `official-documentation` playbook.
- Preserved the exact 8,454-byte Markdown artifact with SHA-256 `31dec99d496b8343d2fa0613e9f7f1f7a67c4e82b1b55b7a1041e480079ae5f0`.
- Registered `SRC-0045` as `pending-ingestion` and created `SOURCE-SUMMARY-0044` plus candidate claims `CLM-0198` and `CLM-0199` at `review-required`.
- The guide explicitly presents the REST order-book request as unauthenticated, conflicting with active `SRC-0041` operation-level security. The conflict remains visible and unresolved; no live API request or credential use occurred.
- No promotion, commit, or push was performed.

## 2026-09-02

- Promoted `SRC-0042` through `SRC-0045` from `pending-ingestion` to `active` after completed validation and independent review.
- Promoted `SOURCE-SUMMARY-0041` through `SOURCE-SUMMARY-0044` and `CLM-0190` through `CLM-0199` from `review-required` to `reviewed`.
- Preserved the unresolved authentication conflict between `SRC-0041` and `SRC-0045`; no live request, credential access, synthesis update, commit, or push was performed.

## 2026-09-03

- Updated `PLATFORM-0002` with reviewed Kalshi environment, origin, signing-path, API-key scope, and response-side scope-visibility evidence from `SRC-0042` through `SRC-0045`.
- Replaced the categorical REST order-book authentication statement with the unresolved conflict between `SRC-0041` operation-level security and `SRC-0045` Quick Start guidance.
- Transitioned `PLATFORM-0002` from `reviewed` to `review-required` pending independent synthesis review; no live request, credential access, commit, or push was performed.

## 2026-09-03

- Promoted `PLATFORM-0002` from `review-required` to `reviewed` after independent synthesis review and validation.
- Synchronized the platform page frontmatter, page registry, and index status while preserving the unresolved `SRC-0041`/`SRC-0045` authentication conflict.
- No synthesis body, raw source, claim, source summary, live request, credential access, commit, or push was involved in this status-only promotion.

## 2026-09-07

- Captured four complete official Polymarket US Markdown pages under the official-documentation playbook, with validated acquisition reports before sequential ID allocation.
- Registered SRC-0046 through SRC-0049 as pending-ingestion, SOURCE-SUMMARY-0045 through SOURCE-SUMMARY-0048 and CLM-0200 through CLM-0207 as review-required.
- Recorded retail public-gateway access, authenticated onboarding boundaries, market slugs, and the native order-book schema without importing international CLOB semantics.
- Preserved broad authentication prose alongside its explicit public exemption, and the Amount decimal-string schema versus numeric-example inconsistency. No staging environment, live success, required-field policy, or complete numeric grammar was inferred.
- Reviewed international synthesis remains unchanged. New evidence requires separate review/promotion and synthesis before downstream implementation authority.
- Capture reports are in /tmp/polymarket-us-intake.yYgNCX. No engine changes, market-data requests, credentials, promotion, staging, commit, or push occurred.

## 2026-09-09

- Completed parent inspection and bounded independent review of SRC-0046–0049, SOURCE-SUMMARY-0045–0048, and CLM-0200–0207. Corrected the quantity locator to include line 92 and explicitly dated mutable standalone claims; reviewer accepted the corrections.
- Promoted the four sources to active and their summaries and eight claims to reviewed following the user's instruction to complete the process. Raw bytes, retrieval dates, and existing reviewed international/Kalshi evidence remain unchanged.
- Created PLATFORM-0003, Polymarket US, as review-required, independently reviewed its full synthesis, and promoted it to reviewed after acceptance. Preserved public/authenticated scope wording, the Amount schema/example inconsistency, optional-field limits, and no invented staging or synchronization guarantees.
- Compared the promotion against an exact pre-promotion working-content snapshot: status fields and matching index status labels only. The stock promotion validator targets HEAD-to-staged diffs; it is not meaningful for these combined uncommitted ingestion/synthesis changes, and no empty-index pass is claimed.
- Registry, raw-hash, acquisition-report, local-link, and whitespace checks passed. Research evidence is ready for downstream planning; no engine change, live request, credential access, milestone activation, staging, commit, or push occurred.

## 2026-10-14

- Captured ten complete official documentation pages (seven Polymarket US, three Kalshi) under the official-documentation playbook. Each structured acquisition report passed before sequential ID allocation; exact canonical raw bytes were hashed with the ingestion helper.
- Registered SRC-0050 through SRC-0059 as pending-ingestion, SOURCE-SUMMARY-0049 through SOURCE-SUMMARY-0058 and 27 candidate claims CLM-0208 through CLM-0234 as review-required. Updated index and registries; no reviewed synthesis was changed.
- US coverage: Orders & Trading, Prices & Market Data, Create Order, Get Order, Cancel Order, Fee Schedule, and Fractional Contracts. Kalshi coverage: refreshed Create Order V2 and Fee Rounding, plus Cancel Order V2. Canonical URLs, retrieval dates, immutable raw hashes, and exact-line claim locators are recorded in the source layer.
- SRC-0057 and SRC-0058 are pending version-2 candidates for SRC-0025 and SRC-0030 respectively; older raw bytes, statuses, claims and reviewed synthesis are preserved. Fee precision/accumulator differences, placement-rule changes, and unknown runtime change dates remain explicit for review rather than silently replacing earlier authority.
- Kept US current and announced future rebate periods distinct, preserved market-dependent contract increments, and separated conceptual order/lifecycle descriptions from API field guarantees. Documentation does not establish calibrated latency, queue position, cancellation-race outcomes, or cross-venue synchronization.
- The parent performed source inspection and a bounded self-consistency review; this is not independent acceptance. Separate review and explicitly authorized promotion/integration remain required before downstream use. Acquisition reports and headers are in /private/tmp/invariant-execution-intake.JfZ4eO and may be temporary.
- Baseline research HEAD was add0b312e5788e0cbabf8a2d35476141872f7da8, one commit ahead of local origin/main 8361a49bcc3519ca17a91c69c46a9b36f3017273. Actual remote state was not queried. No credentials, venue API requests, environment changes, staging, promotion, commit, or push occurred.
- Initial validation flagged SRC-0059 because its API-generation suffix was interpreted as an artifact revision. Retained the truthful first-capture version and recorded the exact downloaded .md URL, following existing Kalshi export records; clarified the distinction in notes. No validator change or invented source revision was used.

## 2026-11-08

- Reverified the exact retained October intake against independently accepted 25-file content manifest 7c821687875a167ff4fbe3221ce75ebb7c8bad8394d24c763d9b779bbea2ab9c; full 170-file working-content manifest was eea88b00c51ebcee2e432e4283481d37fd51656a19973cd4a31b46317a0f60e3. Research HEAD and local origin/main are unchanged; actual remote state remains unqueried.
- Applied the two optional reviewer clarifications: neutral chronology wording in SRC-0050's summary and the rebate-cap locator in SRC-0058's summary. Preserved all raw captures and their original retrieval dates.
- Prepared reciprocal SRC-0025/SRC-0057 and SRC-0030/SRC-0058 version links. Rechecked unchanged CLM-0094/0095 against SRC-0057 and marked them review-required during provenance review. Prepared explicit historical replacement mappings for CLM-0096/0097/0108/0109 to CLM-0228/0230/0231/0232 without rewriting old claim statements.
- Updated existing Polymarket US, Kalshi, Prediction Market Mechanics, and Arbitrage and Execution Risk synthesis as review-required. Preserved venue distinctions, authentication conflicts, native-field limits, date-scoped fee evidence, and the separation between conditional analysis and calibrated predictions.
- User authorization covers clarifications, evidence promotion and synthesis review. No new source acquisition, credentials, venue requests, staging, commit, or push is included. The old temporary acquisition reports are absent; their chronology is not newly verified. Current review uses retained immutable artifacts and the prior independent review record.
- Promoted accepted SRC-0050–0059 to active and their ten summaries plus CLM-0208–0234 to reviewed under the user's authorization. Reaffirmed CLM-0094/0095 with refreshed provenance. Superseded SRC-0025/SRC-0030, their summaries, and CLM-0096/0097/0108/0109 together; raw bytes and historical statements are preserved. Four synthesis pages remain review-required pending their separate review.
- A separate bounded read-only review passed the evidence promotion, refreshed claim provenance, historical mappings, and all four synthesis drafts with no required corrections. Exact reviewed 31-file content manifest: ad3e7921dd7629a4be4c167e34b8fa50d06a13626c5e9c6ab309599d91abf8ea. The reviewer independently reconstructed the earlier accepted intake digest and confirmed the 17-file evidence status-only transition against its working-content snapshot.
- Promoted PLATFORM-0002, PLATFORM-0003, CONCEPT-0002 and STRATEGY-0001 to reviewed after that acceptance. The final transition changes only their status fields, matching registry/index labels and this appended log record. It is checked against an exact pre-transition working-content snapshot; no empty-index result from the HEAD-to-staged promotion validator is claimed.
- Documentary review and promotion do not verify November operations, supersede source retrieval dates, choose a calibrated model, grant analytical trust to captured market data, or authorize executable behavior. All new claims remain scoped to their 2026-10-14 captures. No source bytes, international platform synthesis, credentials, venue operations, staging, commit or push were changed by this review.

## 2026-11-26

- Registered PROCESS-0002 and PROCESS-0003 as review-required companion-system architecture plans. They cover historical relationship discovery, single-venue observation and counterfactual sizing, with diagrams, engine interface boundaries and pilot acceptance cases.

## 2026-12-03

- Compared the active Kalshi Predictions and Polymarket US retail API captures with current publisher exports. Established separate institutional gRPC discovery, reference state and recovery evidence. This is a documentary refresh, with no authenticated or staging observation. Public spot checks were used for candidate event examples and one unauthenticated Kalshi REST book response, not as governed runtime evidence.
- Registered complete official captures SRC-0060–0096 as pending-ingestion with immutable raw hashes, SOURCE-SUMMARY-0059–0095 and candidate claims CLM-0235–0302 at review-required. Replacement candidates point to earlier captures without changing their bytes, reviewed claims, or status. Sources and synthesized claims were assessed separately.
- Updated PLATFORM-0002 and PLATFORM-0003 at review-required with discovery, grouping, rules, stream recovery, sizing and data-rights distinctions. Cross-linked dependent topics and flagged adapter and permission questions on PROCESS-0002 and PROCESS-0003. No reviewed context-pack changes, engine changes, promotion, staging, commit or push.
- Kalshi DCM Rulebook v1.31 did not pass acquisition. The complete KalshiEX DEBTSIZE filing on CFTC documents instead supplies a product-level amendment example. No market-data-only institutional license or separate dated membership trace was accepted.
- Bounded independent review verified all 37 raw artifact hashes against registry and temporary capture, all 68 claim links/statuses, and the inheritance of historical statuses. Applied the review's provenance, wording and whitespace corrections and reran registry/link validation. No second independent review or authorization to promote is implied.
- With user authorization, activated SRC-0060–0096 and promoted SOURCE-SUMMARY-0059–0095 and CLM-0235–0302 after rechecking the bounded review corrections and capture integrity. Prepared reciprocal supersession for nine prior captures and kept their raw bytes and summaries. Reaffirmed 23 unchanged reviewed statements with December citations and marked 15 older claims superseded without changing their statements.
- After checking active provenance and venue-specific boundaries separately, promoted PLATFORM-0002 and PLATFORM-0003 to reviewed documentary synthesis. Architecture plans, context packs and engine remain outside the promotion. Staging observations, historical membership, and account-specific data permissions remain unresolved. No production/staging request, change to raw bytes, workspace staging, commit or push.

## 2026-12-11

- Removed the `review-required` low-level design `PROCESS-0003` (`wiki/architecture/market-discovery-lld.md`) and its two exclusive figures (`wiki/architecture/figures/decision-lineage.svg`, `wiki/architecture/figures/book-update.svg`) per user request to start fresh. Deregistered `PROCESS-0003` from `registry/pages.yaml`, removed its entry from `index.md`, and cleaned up broken LLD links in `wiki/architecture/market-discovery-hld.md`. No raw sources, reviewed pages, or reviewed claims were modified.
- Removed the `review-required` high-level design `PROCESS-0002` (`wiki/architecture/market-discovery-hld.md`), its figure (`wiki/architecture/figures/system-flow.svg`), and the now-empty `wiki/architecture` directory per user request. Deregistered `PROCESS-0002` from `registry/pages.yaml` and removed the `Architecture plans` section from `index.md`. No raw sources, reviewed pages, or reviewed claims were modified.

## 2026-12-12

- Captured and registered five official Kalshi portfolio/reconciliation documentation artifacts (`SRC-0097` Get Balance, `SRC-0098` Get Positions, `SRC-0099` Get Orders, `SRC-0100` Get Fills, `SRC-0101` User Fills WebSocket) as `pending-ingestion` with validated capture reports, canonical SHA-256 hashes, `review-required` summaries (`SOURCE-SUMMARY-0096`–`0100`), and `review-required` claims (`CLM-0303`–`0312`). Reviewed platform synthesis (`PLATFORM-0002`) was left untouched pending review and promotion.
- Attempted acquisition of the official Kalshi Fee Schedule (`https://kalshi.com/fee-schedule`) was blocked by an HTTP 429 Vercel anti-bot challenge (`x-vercel-mitigated: challenge`). Per governance and anti-bot guidelines, no ID was allocated and no record was registered; manual user browser download remains the legitimate capture path.
- Completed one bounded read-only consistency review pass on `SRC-0097`–`SRC-0101`, `SOURCE-SUMMARY-0096`–`0100`, and `CLM-0303`–`0312` (verified all five raw SHA-256 hashes, registry/link checks, and untouched `PLATFORM-0002`). Applied the single required correction (removed uncited external reference to uningested Kalshi `Get Order` docs in `SRC-0099` summary) plus six optional locator/precision refinements across `SRC-0097`–`SRC-0101` and `CLM-0303`/`CLM-0307`/`CLM-0311`.
- Under user authorization to finish the ingestion process, promoted `SRC-0097`–`SRC-0101` to `active` and `SOURCE-SUMMARY-0096`–`0100` plus `CLM-0303`–`0312` to `reviewed`. Raw captures were unchanged, `PLATFORM-0002` synthesis remains separate, and no commit or push was executed.
- Ingested user-supplied official 12-page Kalshi Fee Schedule PDF (`SRC-0102`, effective 2026-07-07, retrieved 2026-12-12) as `pending-ingestion` with validated capture report, canonical SHA-256 hash, `review-required` summary (`SOURCE-SUMMARY-0101`), and `review-required` claims (`CLM-0313`–`0316`). Preserved rounding nuances against `SRC-0058` without mutating reviewed `PLATFORM-0002`.
- Completed one bounded read-only consistency review pass on `SRC-0102`, `SOURCE-SUMMARY-0101`, and `CLM-0313`–`0316` (visually verified all 12 PDF pages, SHA-256 hash, and untouched `SRC-0058` and `PLATFORM-0002`). Applied the single required wording correction (preserving literal p. 3 "on all rails" fee-reservation scope in `SOURCE-SUMMARY-0101` and `CLM-0316`) plus optional precision refinements on enumerated series tickers and `CLM-0314` centicent rounding.
- Under user authorization to finalize `SRC-0102`, promoted `SRC-0102` to `active` and `SOURCE-SUMMARY-0101` plus `CLM-0313`–`0316` to `reviewed`. Raw bytes, `SRC-0058`, and `PLATFORM-0002` remain unchanged; no commit or push was executed.

## 2026-12-16

- Registered 33 official Kalshi Markdown captures (`SRC-0103`–`SRC-0135`) after capture validation, duplicate checks and SHA-256 verification. Twenty refresh earlier pages and thirteen add coverage. Preserved all prior raw versions.
- Prepared summaries `SOURCE-SUMMARY-0102`–`SOURCE-SUMMARY-0134` and claims `CLM-0317`–`CLM-0396` for review. Rechecked 53 earlier claims against new captures. Proposed replacing eight claims on event structure, order rejection, settlement, authentication and discovery.
- Revised the Kalshi platform synthesis, related concept and strategy pages, cross-venue comparisons and earlier summaries. Documented conflicting amendment and settlement-fee language, conditional account coverage, future notices and the disputed numerical example in `SRC-0035`. No live accounts or orders were used.
- The independent review verified all 33 captures and flagged three issues. Updated the fee references in `CLM-0313` and `CLM-0315`, distinguished query filters from returned fields in `CLM-0104` and both series fee summaries, and corrected the handshake 429 explanation in the `SRC-0132` summary. The coordinating review checked each correction against the cited evidence and verified the source and claim dependencies.
- Under the user’s authorization, approved the 33 new sources as `active` and their 33 summaries and 80 new claims as `reviewed`. Superseded 20 earlier sources with their summaries and eight claims (`CLM-0084`, `CLM-0112`–`CLM-0114`, `CLM-0172`, `CLM-0174`, `CLM-0196`, `CLM-0257`). Earlier versions remain discoverable. Reviewed the updated synthesis and corrections alongside the new evidence.
- After promotion, updated the [Phase 3 Kalshi guidance](context/phase-3-architecture-impact.md#kalshi) from reviewed sources and claims. Verified registry integrity, local links and a status-only promotion diff in an isolated Git comparison. The research remains read-only guidance.
