# Open issues

Unresolved items to settle before submission. Items are removed once fixed in
`paper-schema.qmd`.

## Blocking

- **$\omega_i$ is defined but never used.** It appears only in the tuple at
  §2.1 and in the sentence introducing it. The §4 paragraph analysing its
  behaviour on Teams 27 and 9 is commented out, and the Discussion sentence
  that mentioned it was cut during the §5 rewrite. The schema therefore has
  six components, one of which does no work anywhere in the paper. Either
  restore a use — the Team 27 medium-confidence flag is the natural one — or
  drop $\omega_i$ from the tuple.

- **Underdetermination citations are orphaned.** `@gao_nonstandard_2026`,
  `@bertran_many_2026` and `@luo_can_2025` sit only inside the commented-out
  §1 paragraph, so none of them reaches the reference list. (The LLM
  code-generation citations are now cited in the third paragraph of §1.)

- **`schemas/script-team5.R` fits the wrong random-effects structure.** It
  uses `(0 + avgrate01 | refCountry)` — slope only — while Team 5's report
  and their `summary(gm3)` give `(1 + avgrate01 | refCountry)`, an intercept
  and slope correlated at −0.93, with the intercept variance 0.395, the
  largest of the three components. The extraction followed the report's
  prose, which says only "a random effect of skin-tone across referees'
  countries of origin". This is almost certainly the unexplained variance gap
  recorded below, and the script ships in the Appendix. §4.1 reports Team 5
  as reproducing successfully while §5 reports the extraction as having taken
  the literal reading; the two passages do not acknowledge each other.

## Needs the author

- **The GAITD schema (`schemas/schema_draft.yaml`, shown as `@lst-heaping`)
  does not read cleanly to a statistician.** Raised 2026-10-11.
  - *`impute_marital_young` and `impute_education_young` have no effect and
    give the wrong rationale.* In `smqP`, `educ` and `marital` are `NA` for
    all 1,905 respondents under 20 (never collected), so "rather than
    trusting the raw survey response" is wrong. Step 1
    (`complete_case_filtering`) requires both to be non-missing and runs
    first, so it removes every under-20 and steps 4–5 never touch a row;
    38 under-20s with a recorded `SIA` are lost. The script still reproduces
    Table 2, so Yee et al.'s code presumably filters in the same order —
    check their supplement. Options: drop the two entries; rewrite them as
    imputation of values missing by design and move them before step 1; or
    keep them and note they have no effect.
  - *`covariate_selection` rationale contradicts the decision and is
    mis-sourced.* It cites "age, marital status, education and race", but
    age is not in the model and gender is in the model without
    justification. The sentence is Yee et al.'s §1.4 justification for
    deleting cases with missing values, not for choosing covariates. Their
    actual procedure (§5(ii)) regressed a fixed list (gender, race, marital
    status, education) and applied AIC-based stepwise selection; for P1 all
    four survive (Table 2).
  - *Circular rationales and implementation details in three entries.*
    Alteration, deflation and truncation say only "not needed for this model
    specification" / "not appropriate for this response variable", and the
    decisions name VGAM arguments (`A.mix`, `A.mlm`, `D.mix`, `D.mlm`);
    `fit_final_model` says "fit a single vglm". This is the mixing of
    decisions with implementation that the new §1 paragraph criticises
    notebooks for.
  - *Typos and unexplained terms.* `parent_distribution_choice`: "the SIA
    distributions iboth unimodal" ("are both"). The plural refers to the
    ever-smoker and ex-smoker SIA distributions compared in Yee et al.'s
    Figure 3a; say so. "Repeated training/test spikeplots" assumes the reader knows
    the authors split the data (a few 50:50 splits, Yee et al. §5(iii)).
  - *Re-running.* The generated script in `@lst-script-sia` came from the
    current schema. Rationale-only edits are harmless, but removing
    `A.mix`/`D.mix` from decision text changes the generation input, so
    re-run the workflow afterwards to keep the reproduction claim honest.

- **§3 data paragraph still has gaps for a reader new to GAITD.**
  - The schema never says which columns are "selected". The script's
    complete-case filter also requires the seven `passiveSmoke_*` variables
    (Yee et al. sum them into total passive smoke exposure, a P2 covariate),
    which the paragraph and schema do not mention, so the sample definition
    is not fully recoverable from the schema.
  - "Spikeplot" can be defined and cited: Yee et al. attribute the term to
    Cox (2004), *Stata Journal* 4, 66–88 (not yet in the bib).

- **`@fig-res-schema` team IDs.** The figure is now drawn in the qmd from
  `sim-football/res.csv` (the PNG is no longer used), which fixes the
  "Odd Ratio" label. The six teams that seemed to lack a "Reported" point
  (2, 3, 4, 13, 16, 26) are overlapping points, not missing data: all 25
  rows have a reported OR and those six differ by < 0.004. Still open: team
  IDs run to 32 while the text says 29 teams; absent are 7, 12, 17, 18
  (explained as too expensive) plus 19, 22, 29 (unexplained). If the study
  numbers teams on a scale that skips IDs, the text should say so.

- **Appendix prompts: two display issues** (proofread 2026-10-11). The
  extraction prompt shows `=== DATASET SUMMARY === NA` because it is called
  with `data_dict = NA`; pass a placeholder string if the function accepts
  one. Its example YAML prints on one line (newlines lost in the prompt
  string or its printing), which makes the format hard to read.

- **§4.1 carries an author note** questioning whether the subsection is
  needed, kept deliberately for now. Remove before submission.

## Deferred by decision

- **Uncertainty decomposition.** The formal decomposition
  ($V^{\text{total}} = V^{\text{spec}} + V^{\text{impl}}$, and the
  epistemic/aleatoric split) sits commented at the end of §2.3 pending
  simulation results. §5 now makes the argument in prose instead, citing
  `@kendall2017` and `@hullermeier2021`, and maps it onto §4: implementation
  (Teams 1, 23) and extraction (Team 5) are epistemic and expected to recede;
  source ambiguity (Teams 9, 27, 15) is aleatoric and does not. If the
  algebra is ever restored, note that epistemic sits inside $V^{\text{spec}}$,
  so Teams 1 and 23 belong to $V^{\text{impl}}$, not to the epistemic term.

- **Ablation: cut.** Decided. The appendix block was deleted on 2026-10-11
  (its commented-out chunk still executed and broke the render once
  `figures/res-compare.png` was removed). The main-text paragraph remains
  commented out in `paper-schema.qmd`. The commented blocks can be deleted whenever convenient;
  they render nothing.

## Optional leads, not blockers

- **Team 5's report may contain a second text/code mismatch.** Their prose
  says cases were excluded for missing values on "skin-tone-rating, meanIAT
  or meanExp", but their code filters on only two:
  `subset(data.games, !is.na(avgrate) & !is.na(meanIAT))`. Our extraction
  follows the text, so the generated script filters on all three. Cheap to
  test against their reported n = 372,880. If the two variables are missing
  together, as country-level aggregates often are, there is nothing here.

- **Validation iteration counts are citable but partly cosmetic.**
  `sim-football/res.csv` gives `validate_iter_n` of 1 for 3 teams, 2 for 12,
  3 for 9 and 4 for 1. Note that several iterations change only comment
  line-wrapping (Teams 11, 16, 17), so the counts overstate how much real
  repair occurred. The commented chunk in §4 that would tabulate this points
  at `data/res.csv`, which does not exist — the file is `sim-football/res.csv`.

- **A second discussion of LAMBDA is uncited.** Zou and Yuksekgonul, "AI
  Agents for Data Science", same JASA issue as `@donoho2026`, is in Zotero
  but not in the bib.

## Loose ends

- **`Allaire_Quarto_2026` is defined twice in `bibliography.bib`** (v1.10,
  July, and v1.9, March). Keep one.

- **`data/re_df.rds` has a suspect row.** Model 1 (presumed gm0) carries a
  `refCountry` / `var__avgrate01` estimate, which no gm0 specification can
  produce. Models 2–4 match gm1–gm3 structurally, so the mapping used in the
  qmd is right, but model 1 looks contaminated. Invisible in the paper, since
  the chunk that used it is now commented out.

- **The submodule schemas still use the old field names.** 30 files under
  `sim-football/res/*/schema.yaml` use `fork`/`path` and uppercase confidence
  values, where the paper's formalism and the current `tines` prompt use
  `objective`/`decision`. Only the copies under `schemas/` were migrated, and
  only those are shown in the paper. Left alone by decision; worth
  regenerating if the supplementary materials are published as they stand.

- **`script-mod.R` is a hand edit, now disclosed.** The `glmer`→`glmmTMB` and
  `glm`→`feglm` substitution described in `sim-football/README.md` affects
  ~18 teams and is the file the validator starts from. §4 discloses it; the
  four `glmmTMBControl(optimizer = "bobyqa")` repairs in Teams 9, 23, 24 and
  26 are artifacts of that substitution rather than of code generation, so
  they should not be cited as generation failures.

- **`schemas/script-team5.R` step names were hand-corrected.** Its comments
  originally read `covariate_inclusion_decision` and `error_distribution_spec`
  where the schema says `select_covariates` and `distribution_spec`; both
  were renamed so the listing matches the schema beside it. If the script is
  ever regenerated, the mismatch may reappear.

## Resolved

Title and comprehensibility claim; multiverse literature cited (§1 and §2.2);
§4 reframed as a reproducibility test; Teams 9 and 27 reclassified as report
defects, with Team 15 added on the contrast-coding finding, giving a 3/2/1
split (reports / our code generation / unattributed) that the intro, §4 and
§5 now all state consistently; Team 21 written up as unresolved and grouped
with the failures to regenerate rather than with our own; Team 5's model
corrected to gm3 in §4 and §4.1, with one notation shared between them and
the `k` index dropped to avoid colliding with §2.2's $k_i$; §2.1's
required/optional triplet framing removed and the schema file structure
described; §2.3 restructured around the schema carrying the burden of
correctness, with the generation-validation loop and its two limitations;
§5 rewritten — summary, human judgement with the `@donoho2026` premature
autonomy contrast, the three sources of uncertainty, three limitations, and
a forward-looking close; `@sun_lambda_2026` moved to the agent-systems
contrast where it belongs and its duplicate bib entry removed; the
`lm`/`glmer` substitution, the pre-extraction of methodology text, and the
four excluded teams all disclosed; birth-date trial-and-error evidenced from
Teams 21 and 1; full typo and grammar pass on the main text, American
spellings throughout; all bracketed placeholders in §1 resolved.
