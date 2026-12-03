---
page_id: PROCESS-0003
title: Market Discovery and Sizing — Low-Level Design
page_type: process
status: review-required
created_at: 2026-11-26
updated_at: 2026-12-02
sources: [SRC-0003, SRC-0020, SRC-0023, SRC-0069, SRC-0028, SRC-0029, SRC-0078, SRC-0076, SRC-0093, SRC-0058, SRC-0060, SRC-0064, SRC-0066, SRC-0070, SRC-0071]
related_pages: [PROCESS-0002, CONCEPT-0001, CONCEPT-0003, STRATEGY-0001, PLATFORM-0002]
tags: [architecture, contracts, replay, validation]
---

# Market discovery and sizing — low-level design

This plan specifies the proposed companion's storage, messages, engine boundary and test cases. It targets a historical discovery pilot and locally run integration tests against Kalshi and Polymarket US test environments. The function names in the engine interface table are existing Python entry points. The companion commands, records and dispositions below are proposed. [High-level design](market-discovery-hld.md)

## 1. Records, keys and versioning

![Lineage of a sizing decision from listing revisions and event models through fact revisions, human review, quote and fee evidence](figures/decision-lineage.svg)

Use append-only revisions with foreign keys in PostgreSQL. Store raw public payloads by digest outside the database. The transaction that inserts a revision also inserts its pending work into an outbox. Mutable views expose current heads, watchlist membership and job leases. Rebuilding those views from the journal is a recovery operation.

| Record | Identity and essential fields | Invariant or index |
|---|---|---|
| Evidence envelope | Venue or fact source, native locator, payload hash, retrieval or receipt time, optional source time, connector version, stable ingestion offset | Same payload bytes may be observed twice. Deduplicate the blob by hash and preserve the two observations. Publish a DB reference only after the blob is durable. Strip credentials before journaling. |
| Market | `market_id` (internal primary key), `venue`, `native_market_id`, `title` (current display title). Staging and production each use their own catalog database. | Enforce uniqueness on `(venue, native_market_id)` within each database. Prefer the venue’s market title when supplied. Otherwise form a display title from the event title and native outcome label when available. Use the native ID for display until usable text arrives. |
| Market revision | Revision of `market_id` with the title as observed or constructed at the time, native sides, event linkage, rule text, deadlines, lifecycle, resolution references and source envelope. | Update the current title in the same transaction that advances the current revision. A semantic change invalidates dependent mappings. An unchanged poll updates last-seen coverage. Closing a listing suspends observation. Index event, normalized entities and active interval. |
| Event model, mapping and fact revision | Template revision + event identity. Mapping binds a listing side to truth and payout per outcome. Facts store source identity, effective time, known time, disposition and any superseded revision. | Unique reviewed mapping per listing side, model version and revision. Identify the same real event separately from venue event IDs. Preserve contradictory facts with their provenance. |
| Proposal, review and relationship revision | Candidate key includes ordered native leg identities, relation and direction, model/mapping revisions and confirmed fact set. Store rule spans, feasible states, assumptions, exception terms, draft fingerprint and attributed review. | Multiple revisions can concern the same legs. Sort only unordered sets. Unique active dependency edges from each participating contract to its relationship revision. |
| Book journal and checkpoint | Feed, session epoch, subscription, venue message identity/sequence when supplied, raw reference and receive offset. Book checkpoints include native depth and source timestamp with provenance. | A new session starts a new epoch. A sequence belongs to the documented feed scope. A receive time or heartbeat must never fill a missing source timestamp. |
| Observation manifest and fee version | Ordered book identities, epochs and offsets, event/lifecycle revisions, fee-policy IDs, effective periods and references. Record evaluation wall time separately. | Immutable manifest hash identifies the exact books considered. Record missing legs and refusal reasons. Use the same manifest for all size comparisons in a decision. |
| Analysis run, per-size result and decision | Run ID binds manifest, relationship revision, engine revision and policy version. Store each tested quantity, engine status, edge interval and exposure stress. Decision references the capital scenario, resource conflicts and tie-break. | Idempotency key includes input and policy versions. Replayed results retain their original inputs and timestamps. A superseded decision remains inspectable. |

**Time semantics.** `effective_at` is when a fact claims an event occurred. `known_at` is when the system could first use that evidence. Store receipt and reviewer confirmation independently. Replay to a journal offset can use only facts received and confirmed by that offset. A late correction can revise the interpretation of yesterday's event, but cannot change the record of yesterday's decision. Store UTC times, native precision and a monotonic journal ordering for ties.

## 2. Discovery and review protocol

1. **Ingest and match.** A catalog scan records its source scope, pages/cursors, start/end times and completion status. An interrupted scan resumes idempotently. An omitted listing in an incomplete scan never implies closure. Search at listing insertion and backfill when an event template is added. A venue event ID and exclusivity flag are candidate evidence. Establish exhaustiveness against the settlement rules. SRC-0020, CLM-0082–0084. [Reviewed event model](../source-summaries/SRC-0020-get-event.md)
2. **Derive bounded groups.** In the series pilot, check the template's declared partitions and pairs of mapped contract sides. For equivalence, compare paired truth assignments and payout vectors in every feasible state. For a complete binary basket, require the stated unit payout floor in each state. Distinguish identical YES claims from the actual buy sides that together cover the event. Enumerate only registered candidate shapes. Record explicit truncation and the candidate list when a search budget binds.
3. **Handle unmatched listings.** Retrieve by alias, event window, settlement measure and units. Persist the shortlist with retrieval version, rank and reasons. A manual or recorded proposer can name legs, rule-text spans and uncertainty. Ambiguous wordings, missing exceptional outcomes and conflicting facts enter the review queue with their evidence. Changing a title or receiving a new price does not by itself establish a relationship.
4. **Review exact content.** A reviewer checks settlement source, deadline, native sides, void/refund and missing-world treatment. Save explicit completeness and semantic review for the actual draft fingerprint. Model/template approval provides reusable evidence but cannot attest a later relationship draft. For an unresolved exceptional payout, withhold the affected certificate or record an unsupported scope.
5. **Activate or invalidate.** On validation and compilation, create a current relationship revision and its reverse-index entries atomically. When a source rule changes, a fact is retracted or its authoritative source conflicts, suspend every dependent revision before evaluating another update. Recompute and obtain review for changed drafts. Retain prior decisions as of their own information time.

**Operator interface.** A reviewer can list pending proposals with their evidence and submit a decision against an expected fingerprint. A stale fingerprint returns a conflict and displays the newer revision. An analyst can request an evaluation trace by run ID or a replay by journal offset and version manifest. The monitoring role can read watchlist health, exclusions and reasons. Only the reviewer role can write review decisions. The optional text model has neither review permission nor venue credentials.

| Proposed application interface | Request or event | Contract |
|---|---|---|
| `GET /proposals/{revision}` | Immutable revision ID | Return native legs, rule excerpts with locators, event facts, payout matrix, missing evidence and draft fingerprint. |
| `POST /proposals/{revision}/reviews` | Reviewer identity from session, expected fingerprint, decision, completeness declaration, reason and idempotency key | Persist the review and enqueue validation in one transaction. Repeating the same key and content returns the original receipt. Stale content or reuse of a key with different content returns a conflict. |
| `FactRevised` internal event | Event ID, fact revision, predecessor, evidence refs, effective time, known time and commit offset | Invalidate dependencies at the committed generation. Reprocess the event from the confirmed fact set. A duplicate revision causes no additional transition. |
| `GET /decisions/{run_id}` | Run ID | Return the pinned manifest, evaluated quantities and dispositions, including unavailable inputs. A superseded run includes its successor if one exists. |
| `POST /replays` | Event/watchlist, journal range, engine and policy pins, capital scenario, evidence mode and idempotency key | Return an asynchronous job receipt. Replay reads stored evidence. Missing offsets or payloads terminate the run with the affected range. |

### Worked replay case

Use a **synthetic fixture** with the Dodgers and Yankees as labels and a best-of-seven series. Listing A pays YES for “Dodgers win 4–1.” Listing B pays YES for “series lasts five games.” At 1–0 the Yankees could still win 4–1, so B could pay YES while A paid NO. At 2–0 that finish is impossible. Under normal completion the two claims now have identical payouts. Both listings can predate the second result. Only the new *confirmed fact* needs to trigger the search.

Run a second fixture in which A has an earlier deadline and B permits late completion. In a five-game finish after A's deadline, A YES and B NO can both pay zero. Record the failed coverage and the precise state. If B also allows a 50–50 cancellation payout, preserve that state and classify its fractional payout as unsupported by the existing binary compiler. No positive conditional edge can remove either exception. This example is design test data.

## 3. Subscription, recovery and evaluation

![Sequence from market data receipt to durable journal, book update, evaluation refusal or an engine replay result](figures/book-update.svg)

The watch planner reference-counts active relationships by native contract and subscription scope. It subscribes on transition from zero consumers to one. Removal of the final consumer releases the subscription. Poll the catalog on a bounded, rate-budgeted schedule. Stream the approved watchlist and reconcile lifecycle and fee changes separately. If the subscription budget is exhausted, use stable priority and record the uncovered relationships and intervals.

| Book condition | Worker action | Evaluation consequence |
|---|---|---|
| Subscribed, awaiting snapshot | Start epoch and retain messages with offsets. Use only adapter-supported ordering. | Awaiting baseline |
| Valid snapshot and contiguous updates | Replace state on snapshot, apply deltas once in the qualified sequence scope, and advance durable checkpoint. | Eligible for timing and provenance checks |
| Disconnect, sequence gap, conflicting duplicate, or queue overflow | Mark the affected subscription scope degraded before scheduling more work. Start a fresh epoch and establish a new snapshot baseline. | Suspend every dependent relationship, including others on the same affected subscription |
| Slow consumer or crash | Retain raw events. Coalesce redundant **evaluation jobs** by relationship while preserving every book delta. Rebuild from checkpoint plus journal on restart. | Stale work is discarded or logged as superseded. Replay can evaluate intervening states separately. |
| Halt, determination or unknown fee version | Invalidate the relevant lifecycle or economics inputs. Keep all raw records. | Skip and report the specific reason |

The December documentary evidence distinguishes Kalshi per-subscription sequence from its same-market real-time exchange clock, and documents a replacement snapshot procedure for conflated gaps. A REST book has no documented stream handoff. Institutional Polymarket US book recovery is a fresh per-symbol snapshot, while its instrument-state stream has a separate resume token. No documented institutional book sequence marker identifies a specific missed update. Retail named-slug messages have different contracts. Carry product, connection epoch, actual ordering scope, timestamp type, state freshness and book initialization separately. Flag gap intervals as uncertain instead of converting a recovery snapshot into a replay. Keep venue-specific increments and fee applicability attached to each quantity proposal. [Kalshi coverage](../platforms/kalshi.md#book-coverage-and-cross-market-overlap) · [Polymarket US coverage](../platforms/polymarket-us.md#book-recovery-and-quantity-inputs)

**Scheduling and concurrency.** Each dirty job carries the relationship revision, dependency generation and highest input offset seen. A worker leases the job, reads a consistent manifest and computes outside the transaction. Before publishing an active result, compare the current generation and watch status to the captured values. If they changed, archive the superseded result, preserve the newest job, and retry that revision only if eligible. Duplicate deliveries converge on the same decision key. Backoff or pause collection at adapter limits. Surface journal backlog, lost coverage and refused snapshots to the operator.

### Engine contract

Use the local `invariant-engine` baseline recorded in the HLD. The companion's logical operations cross a process boundary as versioned evidence manifests. A dedicated worker turns admissible inputs into the following existing Python calls. It cannot deserialize a prior success record and treat it as a trusted object.

| Step | Existing engine contract | Handling |
|---|---|---|
| Certify | `relationships.validation.validate_draft(draft)` | Supply exact claim bindings, evidence, truth/payoff states, completeness and fingerprint-bound semantic review. Persist the result ID and diagnostics. Revalidate persisted inputs when rebuilding in a new process. |
| Compile | `constraints.compiler.compile_certificate(certificate)` | Use the actual validator-produced certificate. Only supported binary unit-payout constraints advance. Preserve failures for fractional, conditional or otherwise unrepresentable payouts. |
| Evaluate | `opportunities.evaluator.evaluate_opportunity(certificate, constraint, snapshots, quantity, fee_policies)` | One strictly positive quantity, ordered historical venue-native inputs, exact observation-time equality and time-scoped fee data. The engine constructs fresh observations and reevaluates the constraint. A previously computed violation is insufficient. |
| Consume | `OpportunityEconomicsResult.evaluation` and optional `.candidate` | Preserve engine reasons, leg costs, depth slices, fee interval, state economics, aggregate net-edge interval and single-leg complete-failure stress. Only the engine can produce the historical candidate. |

The current economics path covers buy-only underpricing of complements, exhaustive sets and exclusive-and-exhaustive partitions. An implication or equivalence violation alone cannot enter supported economics. A separately reviewed complement basket may qualify when its native sides and payouts support that relationship. Source pins for implementation review are `src/invariant_engine/relationships/validation.py`, `constraints/compiler.py` and `opportunities/evaluator.py` under the engine package, plus `PLAN.md` Milestones 2.3 and 3.

**Input admission has three distinct outcomes.** An approved historical/fixture manifest can enter the worker. A live observational manifest can report original timestamps, skew, age where measurable, sequence and displayed depth. A missing or inconsistent field records an explicit refusal. Until a capture-to-history import contract is accepted, even coincident live timestamps yield observational diagnostics only. A shared read time may label a manifest but cannot substitute for an observation time. Preserve timing failures in the denominator. Do not construct fake timestamps, zero-fee defaults, or trusted snapshots from observational records.

## 4. Counterfactual sizing and shared resources

Start with equal quantities on every leg of a certified unit basket. Use a paper capital scenario with an opening budget per venue, a limit on modeled failed-leg loss, a required net edge and legal quantity increments. Bind all of these to a version. Where actual increments, fees, settlement terms or available paper capital are unknown, report the missing inputs. Reviewed fee change evidence is time-scoped (SRC-0028, SRC-0029, CLM-0104–0107). Rounding evidence alone cannot establish the applicable market-level formula (SRC-0058, CLM-0231–0232). [Kalshi fee evidence](../platforms/kalshi.md)

1. Bound the search by the least available leg depth, venue capital and a declared pilot quantity cap. Enumerate legal positive quantities within that bounded range using exact decimals. Use the engine's cost and fee upper bound to verify affordability at each size. Add zero in the policy layer. The engine API accepts only positive quantities.
2. For each quantity, require a validated historical candidate, positive lower net edge, enough depth, and compliance with each declared exposure and capital constraint. The engine covers complete failure of one leg with the remaining legs fully filled. If policy requires arbitrary partial fills, combined failures or liquidation values, mark the decision unavailable until those scenarios are supported. An absent stress result cannot pass a loss limit.
3. Maximize the lower bound of aggregate full-fill net profit in dollars over feasible quantities. Break ties by lower capital used, then smaller quantity. Return the winning size and the reason the next larger size lost or failed. If every evaluable size fails, select zero with reasons. If necessary evidence or computation is missing, publish “unavailable.” A truncated search may report “best tested” with its range, never a global optimum.
4. For a report allocating one paper budget among simultaneous opportunities, identify shared resources by venue, contract, native side, price level and book version. Rank evaluated choices by descending lower net profit with a stable ID tie-break. A serializable transaction reserves the choice's exact returned depth slices and cash. Consider a smaller already-evaluated choice if capacity runs out. Never alter a historical book to simulate a reservation. Record unallocated choices, and invalidate reservations on book version change, policy change or expiry. This greedy policy can miss a better joint allocation. Independent what-if reports are clearly labeled and their profits cannot be summed.

**Sizing acceptance fixture.** Give each unit basket a certified $1 payout. With explicit illustrative all-in costs, units 1–40 cost $0.96 each and units 41–100 cost $1.01 each. With sufficient budget and passing exposure limits, 40 sets return $1.60 modeled net profit. A 100-set purchase still returns $1.00. The correct choice is 40. Use explicit supported fee inputs in the engine fixture and verify aggregate costs against these totals. Clear the capital budget and the policy must select zero. Remove the applicable fee policy and the decision must become unavailable.

## 5. Test and release plan

Run venue tests with an explicit nonproduction host allowlist and environment-specific credentials. For each adapter, record the API product, two native market IDs, subscription or stream identity, initial baseline per market, update scope and reconnect epoch. Where the venue supplies enough ordering evidence, replay both orders of the price changes: B becomes cheaper before A's offer disappears, and A disappears first. The first trace has a displayed overlap and the second has none. Ambiguous scope or a missing baseline yields an explicit refusal. Use deterministic fixtures for missing or deliberately dropped messages, and label each result by its origin. An inaccessible venue/product remains untested. Production observation is optional for market-behavior questions after integration.

| Acceptance case | Passing observation |
|---|---|
| Historical recall and backfill | A preexisting pair is retrieved when its event model is created and when a qualifying fact arrives. Before the 2–0 confirmation, the replay cannot see that equivalence. A labeled unrelated series remains excluded. |
| Rule amendment or corrected fact | A changed deadline or retracted fact suspends every affected revision. An in-flight evaluation cannot publish a current result on the old dependency generation. Prior reports reproduce from their original manifests. |
| Semantic or engine rejection | A fractional/unknown exceptional payout and an unsupported trade direction are separately visible. A reloaded record carrying a certificate ID cannot bypass validation. |
| Feed integrity | Duplicate/reordered data, reconnect, a shared-subscription gap and a crash after journaling produce either the reference book on replay or an explicit refusal. No affected relationship remains eligible during recovery. |
| Time and import boundary | Unequal source instants remain unequal after batch collection. A genuinely synchronized, admitted fixture reaches evaluation. A live capture with identical times stays observational until the import path is accepted. |
| Sizing and contention | The 40/100 case passes. Fee rounding, fee bounds, unknown fees, a thin leg, binding failed-leg loss and a zero budget have distinct results. Two overlapping baskets cannot consume the same depth or cash twice. |
| End-to-end replay | Restore a clean catalog and journal through the same offset with pinned code, rules and policy. Outcomes, reason codes and normalized decision digests match. Replay uses stored model proposals. Wall-clock processing metrics are separate. |

**Operator report.** Each row includes event, contract sides, evidence references, review revision, journal offset, eligibility or skip reason, timing and book health. Eligible rows add tested sizes, modeled cost, fee bounds, lower net profit, modeled failed-leg loss, chosen quantity and binding constraint. Group observation-only rows separately. Report discovery precision/recall against reviewed labels, queue delay and review time, feed gaps and resync duration, comparable/attempted counts, and quote survival at declared delays. Quote survival is a display metric. Calibrating fills needs separate evidence. SRC-0003, §3 (CLM-0013). [Execution research](../strategies/arbitrage-and-execution-risk.md)

**Pilot exit.** Preserve the complete work manifest, labeled fixtures and replay report. Report skipped denominators and unverified feed assumptions even if every observed basket was ineligible. Before a later live integration, review catalog enumeration, authoritative fact identity and correction behavior, source timestamps, subscription sequence scope, dynamic fee semantics, and the engine's trust boundary for imports. Explicitly decide whether observed opportunities and review workload warrant that investment. The pilot produces no order intents.
