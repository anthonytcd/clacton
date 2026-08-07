# AGENTS.md --- Clacton Research Project

## Required context

Before modifying any Clacton election model, analysis, dataset, or
documentation, read:

`research/clacton/RESEARCH_CONTEXT.md`

Treat it as the current research handoff.

## Evidence discipline

For every material input or conclusion, distinguish:

-   **Confirmed fact**
-   **Reconstructed / inferred**
-   **Model assumption**

Never silently convert an inference into a fact.

## Survation geography

The four-area ward mapping in `RESEARCH_CONTEXT.md` is a working
reconstruction, not an officially published Survation lookup.

The Outer Clacton mappings have higher confidence than the exact Great
Clacton West/East boundary.

Do not change the mapping merely to improve model fit. A change should
require new geographic, methodological, or primary-source evidence.

## Modeling rules

-   Preserve raw poll data separately from transformed/model outputs.
-   Make denominator choices explicit.
-   Keep undecided/refused treatment explicit.
-   Keep population, adult population, local-government electorate, and
    parliamentary electorate conceptually separate.
-   Prefer bounded probability-like inputs where the concept is a
    probability.
-   Avoid unexplained ad hoc multipliers.
-   Treat unknowns as uncertainty.
-   Prefer scenario/sensitivity analysis over false point precision.
-   Keep sampling error and model uncertainty distinct.
-   Document source date/vintage for every external dataset.

## Reproducibility

Where possible:

-   store raw inputs separately;
-   implement transformations in code rather than manual spreadsheet
    edits;
-   add assertions for totals and shares;
-   make ward-to-region mapping a single explicit lookup table;
-   retain source URLs/identifiers;
-   write intermediate outputs so assumptions can be audited.

## Before presenting a result

Check:

1.  Do region totals reconcile?
2.  Is the denominator correct?
3.  Are undecideds/refused handled as intended?
4.  Is turnout adjustment being applied exactly once?
5.  Are population and electorate being confused?
6.  Are inferred Survation geographies labeled as inferred?
7.  Is uncertainty reported at an appropriate level?

## Research behavior

If new evidence contradicts the current handoff, do not force the
evidence to fit the model. Update the handoff, record what changed and
why, then rerun affected analysis.
