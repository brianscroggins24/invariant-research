---
page_id: SOURCE-SUMMARY-0034
title: "Makers and Takers: The Economics of the Kalshi Prediction Market"
page_type: source-summary
status: reviewed
created_at: 2026-07-09
updated_at: '2026-12-16'
source_id: SRC-0035
sources:
  - SRC-0035
related_pages:
  - CONCEPT-0004
  - STRATEGY-0002
tags:
  - kalshi
  - maker-taker
  - favorite-longshot-bias
  - market-microstructure
  - prediction-markets
  - fees
---

# Source Summary

## Citation

Bürgi, Constantin, Wanying Deng, and Karl Whelan. "Makers and Takers: The Economics of the Kalshi Prediction Market." University College Dublin working paper / author-hosted PDF, January 2026. Source ID: `SRC-0035`. Canonical PDF: `https://www.karlwhelan.com/Papers/Kalshi.pdf`.

## Source Type

Research paper. The authors study Kalshi's quote-driven microstructure using transaction-level data, maker/taker roles, and a simple model of belief sorting and probability distortion.

## Purpose or Research Question

The paper asks how Kalshi's quote-driven structure affects prices and returns, whether maker and taker outcomes differ, how fee rules shape realized returns, and whether a model with heterogeneous beliefs and probability weighting can reproduce the observed favorite-longshot pattern.

## Methodology

The authors use Kalshi API data at the transaction level, classify maker and taker sides directly from the platform records, compute pre-fee and post-fee returns by price band, run Mincer-Zarnowitz regressions for forecast accuracy, and calibrate a one-shot structural model with maker/taker sorting and biased beliefs.

## Data or Evidence Used

The authors sampled Kalshi trades from 2021 through April 2025. Their 46,282 distinct YES contracts span 12,403 events. Observations taken at closing and at daily intervals up to ten days earlier yielded 156,986 YES prices and 313,972 prices including the matching NO sides. The same contract can contribute more than once. [SRC-0035, §3.1, PDF p. 9]

## Main Findings

- Kalshi is quote-driven: makers post offers to buy Yes or No, takers accept offers, and the API records maker/taker side directly.
- Prices become more accurate as markets approach closing, but they still exhibit a strong favorite-longshot bias.
- Low-price contracts lose far more often than needed to break even after fees.
- High-price contracts can earn small positive returns.
- Before fees, the sample average per contract was about −20%. The authors distinguish this from the zero aggregate return across invested dollars before fees. [SRC-0035, §3.3, PDF p. 17]
- Both groups had negative average returns after the study’s fee treatment. Makers averaged −9.64% and takers −31.46%. The authors imputed taker fees for a 100-contract purchase and applied no maker fee for their study period. [SRC-0035, PDF pp. 6, 17, 27]
- During the sample period, taker fees were a material part of the execution-cost story.
- The model with biased beliefs toward 0.5 fits the observed maker/taker pattern better than a model with only unbiased belief heterogeneity.

## Important Claims

- [CLM-0120] The 2021–April 2025 sample covers 46,282 distinct YES contracts across 12,403 events. [SRC-0035, §3.1, PDF p. 9]
- [CLM-0127] The sample required at least $1,000 traded at close, a final spread of at most 20¢ and at least 24 hours open. The authors also excluded 63 YES contracts with inconsistent trade data. [SRC-0035, §3.1 and footnote 2, PDF p. 9]
- [CLM-0121] Kalshi is quote-driven and the API directly identifies maker and taker side.
- [CLM-0122] Prices become more accurate as markets approach closing.
- [CLM-0123] Kalshi prices exhibit a favorite-longshot bias.
- [CLM-0128] Low-price contracts win less often than needed to break even after fees.
- [CLM-0129] High-price contracts earn small positive returns.
- [CLM-0130] The average pre-fee return per sampled contract was about −20%. [SRC-0035, §3.3, PDF p. 17]
- [CLM-0124] Makers lost less on average than takers after the authors’ fee adjustments. [SRC-0035, §4, PDF p. 27]
- [CLM-0125] The study reports a historical taker fee of `0.07P(1-P)` per contract with price P in dollars. [SRC-0035, PDF pp. 6, 17]
- [CLM-0131] During the sample period the total taker fee was rounded up to the nearest cent. [SRC-0035, PDF pp. 6, 17]
- [CLM-0132] The authors report 1.77% of price for a 50¢ contract in a 100-contract lot. The example is disputed below. [SRC-0035, §3.3, PDF p. 17]
- [CLM-0126] The calibrated model needs a bias toward overstating low probabilities; unbiased belief heterogeneity alone does not reproduce the observed maker-taker return pattern.

## Limitations

The sample excludes short-duration, thinly traded and wide-spread contracts under the filters above. The reported returns depend on the authors’ historical fee assumptions. The model abstracts from trading over time, and the paper discusses liquidity, unmatched orders and return variance as limits on interpretation. [SRC-0035, PDF pp. 6, 9, 17, 31–34, 40]

## Review Checklist Coverage

- Sampling restrictions and contract counts are given in §3.1 and footnote 2, PDF p. 9, as summarized above. [SRC-0035, CLM-0120, CLM-0127]

- Price measure: traded contract prices from Kalshi's API, with returns computed from those prices and the sample-period taker-fee rule.
- Maker/taker distinction: direct transaction-level maker/taker labels from Kalshi's API.
- Historical taker fee imputation follows the study’s sample rules. [SRC-0035, PDF pp. 6, 17]
- Fee changes after the sample: not analyzed as a post-sample policy result.
- Favorite-longshot bias measurement: win-fraction plots, return-by-price plots, and Mincer-Zarnowitz regressions.
- YES/NO book interpretation: the paper describes a quote-driven market with makers posting Yes or No offers and takers accepting them.
- Heterogeneous beliefs model: yes, with sorting into maker/taker decisions.
- Behavioral probability weighting: yes, the calibration uses a shift toward overstating low probabilities.
- Unique identification of the structural model: no; the paper says multiple parameter combinations provide similar fit quality.
- Annualized returns: no; the paper explicitly says the returns are not annualized.
- Liquidity and non-fill risk are among the limitations the authors discuss. [SRC-0035, §6, PDF p. 40]
- Prospective strategy interpretation: unsupported as a live trading guarantee.

## Version Selection Rationale

The inspection workflow checked the author-hosted PDF at `https://www.karlwhelan.com/Papers/Kalshi.pdf` and did not locate a separate complete public version during the batch. The artifact is complete, inspectable, and internally dated to January 2026 on the title page with PDF metadata creation date `2026-01-29`. The repository records `version: 1` as the first captured source-record version, not as an assertion of an external paper-version suffix. No external version ambiguity remains in the captured artifact itself.

## Relevance to Invariant

This paper is primary empirical evidence on Kalshi market microstructure, maker/taker economics, fee effects, and price distortion. It is relevant to later execution, replay, and microstructure modeling work, but it is not production configuration and it does not establish a timeless trading edge.

## Conflicts With Existing Knowledge

- **Disputed example.** The reported 1.77% cannot be reproduced from the paper’s own fee formula, price, lot size and rounding rule as stated. Preserve the authors’ number as their reported result and exclude it from fee calibration pending clarification. [SRC-0035, §3.3, PDF p. 17, CLM-0132]
- The paper provides empirical Kalshi evidence, so it should not be used as a proxy for current documentation or current fee policy.
- The sample-period fee and return figures are historically bounded and should not be generalized to all future Kalshi trading.
- The paper's calibration result supports a behavioral interpretation, but it does not by itself establish a deployable strategy or a universal account-level profit pattern.

## Wiki Pages Affected

- [Liquidity Provision and Execution Quality](../strategies/liquidity-provision-and-execution-quality.md)
- [Market Accuracy and Price Discovery](../concepts/market-accuracy-and-price-discovery.md)

## New Research Questions

- How do current Kalshi fees change the maker/taker return split observed in the sample period?
- How much of the measured return gap survives after accounting for current fee schedules, capital lockup, and missed fills?
- Can a deterministic execution model reproduce the paper's maker/taker sorting without the paper's simplifying assumptions?

## Review Notes

The `academic-research` playbook applies. This review distinguishes empirical sample means, model assumptions and the unresolved fee illustration in the January 2026 working paper.
