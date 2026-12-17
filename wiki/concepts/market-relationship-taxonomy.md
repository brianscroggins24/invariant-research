---
page_id: CONCEPT-0001
title: Market Relationship Taxonomy
page_type: concept
status: reviewed
created_at: 2026-06-28
updated_at: 2026-12-16
sources:
  - SRC-0003
  - SRC-0004
  - SRC-0005
  - SRC-0007
  - SRC-0008
  - SRC-0009
  - SRC-0098
  - SRC-0109
  - SRC-0117
  - SRC-0118
  - SRC-0119
  - SRC-0123
  - SRC-0129
related_pages:
  - CONCEPT-0002
  - CONCEPT-0003
  - THEORY-0001
  - STRATEGY-0001
  - PLATFORM-0001
  - PLATFORM-0002
tags:
  - prediction-markets
  - taxonomy
  - arbitrage
  - relationship-model
---

# Market Relationship Taxonomy

## Purpose

Define the logical relationships that may exist among prediction-market propositions, outcomes, markets, conditions, and contracts. This is a synthesis page: it combines reviewed evidence, but it does not introduce a venue-neutral ontology that erases platform differences.

## Scope and Terminology

- `SRC-0003` frames arbitrage discovery as a dependency problem over conditions and related markets, not as a simple single-market price check. [CLM-0005] [CLM-0006] [CLM-0011] [CLM-0012]
- `SRC-0005` formalizes feasible payoff vectors and the marginal polytope for outcome spaces defined by integer programs. [CLM-0024] [CLM-0025]
- Polymarket uses markets, conditions and outcome tokens. Kalshi uses series, events and markets. [SRC-0007, CLM-0045, CLM-0046] [SRC-0008, CLM-0048, CLM-0049] [SRC-0123, line 15, CLM-0080] [SRC-0117, lines 15–17, CLM-0082] [SRC-0118, lines 15 and 148–159, CLM-0085]
- `SRC-0004` reuses these ideas as practitioner interpretation. It is useful context, but it is not primary evidence for the underlying theory. [CLM-0014] [CLM-0015] [CLM-0016] [CLM-0021] [CLM-0022] [CLM-0023]

## Propositions, Outcomes, Markets, and Contracts

- A proposition is the truth-bearing statement under analysis.
- An outcome is a realized truth assignment or payout-relevant state.
- A market is the venue-local tradable wrapper around one or more propositions.
- A contract is the venue-local instrument or token representation used to carry exposure.
- Repository synthesis: the same logical proposition can map to different venue-specific objects, so the taxonomy must be relationship-first rather than identifier-first.

## Implication

- `A implies B` means `A` being true requires `B` to be true.
- Implication creates price constraints, but it does not imply a profit opportunity by itself. `SRC-0003` shows that dependency checks become useful because implication-like structure can create arbitrage candidates. [CLM-0005] [CLM-0006] [CLM-0011] [CLM-0013]
- A one-way implication is weaker than equivalence.

## Equivalence

- Two propositions are equivalent only when each implies the other.
- Equivalence is stronger than implication and should be treated as a tighter logical constraint on price and payout relationships.
- `SRC-0005` supports this framing indirectly by showing that coherent prices must lie in the marginal polytope of feasible payoff vectors. [CLM-0024] [CLM-0026]

## Mutual Exclusivity

- Mutual exclusivity means at most one proposition in a set can be true.
- It differs from independence: exclusive propositions are linked by structure, while independent propositions are not.
- Grouping gives a candidate set. The resolution rules determine which outcomes can coexist.
- On Kalshi, `mutually_exclusive=true` identifies `MECNET`. At most one market in the event can resolve YES. That leaves zero winners possible unless the contract rules establish exhaustiveness. A false flag covers both directional netting (`DIRECNET`) and an empty netting type. It proves neither that multiple YES outcomes are feasible nor that collateral return is unavailable. [SRC-0117, lines 179–200, CLM-0083]
- Kalshi limits collateral return to the event and requires account or subtrader enablement. The position record separately exposes `netting_enabled`. Researchers should check the payout relationship and collateral treatment independently. [SRC-0117, lines 179–200] [SRC-0098, lines 329–335, CLM-0306]

## Complement Relationships

- Exactly one of a pair of complementary propositions is true in each possible state.
- Complementarity is stronger than mere exclusivity because it pins down the full binary outcome pair.
- Polymarket represents the two outcomes with tokens. Kalshi’s market schema admits both binary and scalar markets. In a scalar settlement, YES receives the settlement value and NO receives $1 less that value per contract. The payouts add to $1 before adjustments even when both are positive. A pair of complementary truth values requires a binary determination. [SRC-0008, CLM-0048, CLM-0049, CLM-0050] [SRC-0118, lines 148–159, CLM-0085] [SRC-0129, lines 21–24 and 33–35]

## Subset and Superset Relationships

- If one proposition is a subset of another, then the smaller proposition can only be true when the larger proposition is true.
- Subset relationships create price constraints because they restrict the feasible payoff region.
- `SRC-0005` provides the theoretical language for these constraints through valid payoff vectors and the marginal polytope. [CLM-0024] [CLM-0025]

## Conditional Relationships

- Conditional relationships depend on another proposition, event state, or market grouping.
- `SRC-0003` uses topic and end-date filtering as a heuristic prefilter before testing cross-market dependencies. [CLM-0012]
- Kalshi’s combo rule depends on the selected legs and `allowed_leg_misses`. Zero requires every selected leg to win. A positive allowance requires at least the number of selected legs minus the allowance to win. An omitted allowance on a combo leaves the rule unknown. Treating every combo as a conjunction would exclude valid winning states. [SRC-0118, lines 381–397, CLM-0298] [SRC-0109, lines 209–220]
- Repository interpretation requires deterministic validation before using any candidate relationship as a constraint.

## Candidate-Pair Generation

- `SRC-0003` reduces dependency search by topic embedding, shared topic, and shared end date. [CLM-0012]
- `SRC-0004` repeats that dependency-search framing as practitioner guidance, but the article’s roadmap language should not be promoted to primary evidence. [CLM-0014] [CLM-0016]
- Kalshi’s original series filing (`contract_url`), current terms (`contract_terms_url`) and settlement sources serve different purposes. Check the applicable wording and determination source before accepting equivalence. [SRC-0123, lines 165–183, CLM-0081]
- The available list can omit related markets. Older events remain accessible while their archived markets leave the nested response. Unscoped live and historical market lists omit on-demand `KXRFQ` markets. Kalshi documents explicit ticker, event or series filters for these markets, and `mve_filter=exclude` skips them. [SRC-0117, lines 15–17 and 87–114] [SRC-0119, lines 28–34] [SRC-0109, lines 859–871]
- A candidate list therefore needs a stated scope and coverage limits.

## Deterministic Validation

- `SRC-0003` pairs heuristic screening with structural checks and manual review. [CLM-0012] [CLM-0013]
- `SRC-0005` shows why deterministic validation matters: feasible payoff vectors are constrained by a compact integer-program representation rather than by ad hoc reasoning. [CLM-0025] [CLM-0027]
- Repository synthesis: final acceptance should be evidence-based and deterministic, not purely LLM-driven.

## Relationship Confidence and Uncertainty

- High confidence: supported by primary paper theory or explicit official documentation.
- Medium confidence: supported by practitioner interpretation that is consistent with the primary sources, but not itself primary evidence.
- Low confidence: heuristic candidate relationships that need deterministic validation.
- Open: any relationship that depends on mutable venue behavior, undocumented fill rules, or untested platform assumptions.

## Relationship Versus Arbitrage

- A logical relationship alone gives no guarantee of executable profit.
- `SRC-0003` shows that arbitrage candidates can arise from relationship structure, but execution risk, depth, and fees still matter. [CLM-0005] [CLM-0006] [CLM-0013]
- `SRC-0005` shows that coherent prices are a feasibility property of the market-maker model, not a guarantee that a trading plan is executable in a live venue. [CLM-0024] [CLM-0026] [CLM-0031]

## Platform Terminology Caveats

For discovery research, see the venue notes on [Kalshi milestones and event tickers](../platforms/kalshi.md#native-grouping-and-metadata) and [Polymarket US event, series and instrument identifiers](../platforms/polymarket-us.md#native-grouping-and-rule-metadata). Native grouping does not establish a logical relationship.

- Polymarket terms: market, condition, outcome token, YES/NO, CLOB. [CLM-0045] [CLM-0046] [CLM-0048] [CLM-0051]
- Kalshi series describe recurring events. Events group markets. Settlement rules and any combo threshold determine the relevant payoff states. [SRC-0123, line 15, CLM-0080] [SRC-0117, lines 15–17, CLM-0082] [SRC-0118, lines 148–159 and 381–397, CLM-0085, CLM-0298]
- Do not collapse these into a single universal vocabulary.

## Open Questions

- Which scalar payout functions permit equivalence after accounting for the applicable determination rules and adjustments? [SRC-0129, lines 21–24 and 33–35]
- Can candidate generation be made deterministic enough to reduce manual review without overfitting venue-specific terminology?
- What relation classes are stable enough to move from synthesis into deterministic engine rules?

## Related Pages

- [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md)
- [Resolution and Settlement](../concepts/resolution-and-settlement.md)
- [Combinatorial Market Making](../theory/combinatorial-market-making.md)
- [Arbitrage and Execution Risk](../strategies/arbitrage-and-execution-risk.md)
- [Polymarket](../platforms/polymarket.md)
- [Kalshi](../platforms/kalshi.md)

## Sources and Claims

- `SRC-0003`: [CLM-0005], [CLM-0006], [CLM-0011], [CLM-0012], [CLM-0013]
- `SRC-0004` practitioner interpretation only: [CLM-0014], [CLM-0015], [CLM-0016], [CLM-0021], [CLM-0022], [CLM-0023]
- `SRC-0005`: [CLM-0024], [CLM-0025], [CLM-0026], [CLM-0027], [CLM-0031]
- Polymarket terminology and tokens [SRC-0007, CLM-0045, CLM-0046] [SRC-0008, CLM-0048, CLM-0049, CLM-0050] [SRC-0009, CLM-0051]
- Kalshi objects and discovery [SRC-0123, CLM-0080, CLM-0081] [SRC-0117, CLM-0082, CLM-0083] [SRC-0118, CLM-0085, CLM-0086, CLM-0298] [SRC-0119, lines 28–34] [SRC-0109, lines 209–220 and 859–871]
- Kalshi netting and payout [SRC-0098, CLM-0306] [SRC-0129, lines 21–24 and 33–35]
