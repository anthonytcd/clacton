# Clacton 2026 By-Election --- Research Context

## Purpose

This file is the working research handoff for analysis of the 2026
Clacton parliamentary by-election, with particular emphasis on
interpreting the July 2026 Survation poll and building a practical
turnout/election model.

Treat this document as a research state file, not as a claim that every
inference below has been independently confirmed.

## Research standards

Maintain three evidence classes:

1.  **Confirmed fact** --- directly supported by a primary source,
    official dataset, or the Survation tables.
2.  **Reconstructed / inferred** --- derived from multiple pieces of
    evidence but not explicitly published by Survation.
3.  **Model assumption** --- an analytical choice used for prediction.

Do not silently promote an inference or assumption to a confirmed fact.
Preserve source provenance and note uncertainty.

## Core Survation poll

Poll: Survation, Clacton by-election polling, July 2026.

Working source workbook: `Clacton_2026-07-29_Tables(2).xlsx`

The poll contains four geographic categories:

- Great Clacton West
- Great Clacton East
- East of Outer Clacton
- West of Outer Clacton

These labels should be treated as **Survation survey geography**, not official Tendring ward names.

### Geographic bases

| Survation area | Unweighted base | Displayed weighted base |
|---|---:|---:|
| Great Clacton West | 171 | 136 |
| Great Clacton East | 111 | 131 |
| East of Outer Clacton | 121 | 131 |
| West of Outer Clacton | 99 | 105 |
| Total | 502 | 502 |

The displayed weighted area bases sum to 503 because individual weighted bases are rounded.

Survation's methodology states that data were weighted by age, sex, ward, employment, highest level of qualifications, and past vote in 2024 and 2016. This is important: Survation possesses underlying ward information even though the published cross-tabs use four broader geographic groups.

## Working reconstruction of Survation geography

**Status: reconstructed / inferred, not published by Survation.**

### Great Clacton West

- Bluehouse
- Cann Hall
- Coppins
- St James

Confidence: approximately **80–85%**.

### Great Clacton East

- Burrsville
- Eastcliff
- Pier
- St Bartholomew's
- St John's
- St Paul's

Confidence: approximately **80–85%**.

The exact Great Clacton West/East boundary is the largest remaining geographic uncertainty. Eastcliff / the Holland-on-Sea edge deserves particular caution.

### East of Outer Clacton

- Frinton
- Homelands
- Kirby Cross
- Kirby-le-Soken & Hamford
- The Oakleys & Wix
- Thorpe, Beaumont & Great Holland
- Walton

Confidence: approximately **90–95%**.

### West of Outer Clacton

- Little Clacton
- St Osyth
- The Bentleys & Frating
- Weeley & Tendring
- West Clacton & Jaywick Sands

Confidence: approximately **95%**.

## Ward-level 18+ population working data

The working population base was constructed from ONS ward-level mid-2022 population estimates using 2023 ward boundaries and summing ages 18+.

| Ward | ONS code | 18+ population |
|---|---|---:|
| Bluehouse | E05011934 | 4,597 |
| Burrsville | E05011936 | 4,565 |
| Cann Hall | E05011937 | 4,854 |
| Coppins | E05011938 | 5,667 |
| Eastcliff | E05011943 | 2,498 |
| Frinton | E05011944 | 4,920 |
| Homelands | E05011946 | 3,167 |
| Kirby Cross | E05011947 | 2,888 |
| Kirby-le-Soken & Hamford | E05011948 | 2,957 |
| Little Clacton | E05011950 | 2,652 |
| Pier | E05011951 | 2,128 |
| St Bartholomew's | E05011952 | 5,172 |
| St James | E05011953 | 6,123 |
| St John's | E05011954 | 5,615 |
| St Osyth | E05011955 | 4,540 |
| St Paul's | E05011956 | 2,216 |
| The Bentleys & Frating | E05011958 | 3,021 |
| The Oakleys & Wix | E05011959 | 2,510 |
| Thorpe, Beaumont & Great Holland | E05011960 | 2,940 |
| Walton | E05011961 | 2,673 |
| Weeley & Tendring | E05011962 | 2,607 |
| West Clacton & Jaywick Sands | E05011963 | 4,813 |
| **Total** | | **83,123** |

Do not treat these 2022 population values as exact 2026 population counts. They were used primarily to test relative geographic size.

## Population fit of the reconstructed four regions

| Region | Reconstructed 18+ population | Share |
|---|---:|---:|
| Great Clacton West | 21,241 | 25.55% |
| Great Clacton East | 22,194 | 26.70% |
| East of Outer Clacton | 22,055 | 26.53% |
| West of Outer Clacton | 17,633 | 21.21% |
| Total | 83,123 | 100% |

Approximate Survation weighted shares from displayed bases were around:

- Great Clacton West: 27.1%
- Great Clacton East: 26.1%
- East Outer: 26.1%
- West Outer: 20.9%

Because the displayed bases are rounded and the population source predates the poll, do not optimize the mapping to tiny decimal differences.

## Independent political fingerprint

Survation's likelihood-to-vote-adjusted general-election intention produced approximately:

| Area | Labour | Reform | Conservative | Lib Dem | Green |
|---|---:|---:|---:|---:|---:|
| Great Clacton West | 7.7% | 49.8% | 5.1% | 3.2% | 12.1% |
| Great Clacton East | 5.0% | 36.2% | 9.0% | 10.5% | 5.4% |
| East Outer | 11.0% | 42.1% | 11.3% | 3.2% | 4.5% |
| West Outer | 3.6% | 53.5% | 8.4% | 3.5% | 5.9% |

Reform-strength ordering:

`West Outer > Great Clacton West > East Outer > Great Clacton East`

This ordering was used only as an independent validation fingerprint, not as the original population-fit objective.

## EU rerun fingerprint

| Area | Join EU | Stay Out |
|---|---:|---:|
| Great Clacton West | 37.8% | 42.2% |
| Great Clacton East | 29.4% | 50.4% |
| East Outer | 34.3% | 52.3% |
| West Outer | 23.2% | 56.2% |

West Outer is the most strongly "Stay Out" area. Great Clacton West is more politically mixed: strong Reform support coexists with the largest pro-EU minority and relatively strong Green support.

## Why the reconstruction was accepted as sufficient

The mapping was frozen for modeling because several independent checks broadly converged:

- official 22-ward constituency geography;
- geographic contiguity/coherence;
- relative 18+ population fit;
- electorate-size cross-checks;
- political fingerprints from Survation;
- EU-attitude fingerprints;
- Census qualification/economic-profile checks;
- independent Tendring geographic groupings, especially in the eastern outer area.

The Outer Clacton assignments are stronger than the exact urban Great Clacton West/East split.

Further optimization of marginal urban ward assignment was judged likely to add false precision relative to larger uncertainties such as sampling error from an n≈502 poll, likelihood-to-vote assumptions, by-election turnout behavior, protest voting, candidate-specific mobilization, registration/electorate changes, and vote transfer/abstention behavior.

## Census validation notes

Census 2021 tables useful for future validation include:

- TS007 / TS007A — age
- TS062 — NS-SEC
- TS066 — economic activity
- TS067 — highest qualification

Always aggregate **counts**, then calculate region percentages. Do not average ward percentages.

For a category k:

`P(region,k) = sum(N(ward,k)) / sum(N(ward,total))`

Use exact GSS ward codes. Generic ward names such as "Walton" can match unrelated wards elsewhere in England.

## Research sources used

Primary / high-value sources include:

- Survation Clacton July 2026 poll tables and methodology.
- Tendring District Council ward, polling-district, electoral-register and boundary-review materials.
- ONS ward-level population estimates.
- ONS / Nomis Census 2021 ward datasets.
- Tendring election/by-election results.
- Tendring planning / Strategic Housing Market Assessment material where useful for independent geographic validation.

When implementing a model, store source URLs or source identifiers beside imported data wherever practical.

## Modeling principles established in the broader Clacton project

The project is trying to predict **actual by-election turnout and vote**, not merely restate headline voting intention.

- Keep raw poll support separate from turnout adjustment.
- Remove undecided/refused only when the calculation explicitly calls for a decided-voter share.
- Do not assume all supporters have equal turnout probability.
- Avoid arbitrary multipliers greater than 1 when a component is conceptually a probability. Prefer bounded 0–1 quantities where appropriate.
- Candidate-specific novelty/protest support can have different turnout dynamics from established-party support.
- Binface has no historical Clacton voting habit specific to him; do not manufacture one.
- Treat unknown turnout components as uncertainty, not as evidence for a preferred outcome.
- Prefer sensitivity analysis and scenario ranges to an overfit point estimate.
- Keep sampling uncertainty distinct from model uncertainty.

## Current working task

The four-area Survation geography is considered sufficiently reconstructed for use in the turnout/election model.

The next modeling work should focus on using the four regions to estimate:

1. eligible / registered electorate;
2. plausible by-election turnout by region;
3. candidate-specific turnout propensity;
4. vote transfers, abstention and protest behavior;
5. constituency-level aggregation;
6. sensitivity ranges and uncertainty.

## Do not silently change

Before changing any of the following, document the reason:

- the 22-to-4 working ward mapping;
- the distinction between population and registered electorate;
- whether undecided/refused respondents are included in a denominator;
- turnout-propensity assumptions;
- candidate-specific protest-vote assumptions;
- treatment of unknown values;
- source vintage.

If a better primary source contradicts this handoff, prefer the primary source and record the change.
