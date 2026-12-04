# StoryLens Adaptation Scout Evaluation Results

The log preserves the 0.1.1 observations and 0.2.0 release validation. The successful clean-install retest covered the frontmatter fix before it was versioned as 0.2.1. The full AS-01–17 regression suite remains pending on 0.2.1. See the [test plan](test-cases.md).

## Run details

| Field | Value |
|---|---|
| Evaluation date | Pending |
| Reviewer | Project owner (manual testing of the four operating modes) |
| Model and environment | Pending |
| Skill revision under test | 0.1.1 |

For each case, capture the inputs in the run evidence table and record the observed output or a transcript reference in Actual Results. Record **Pass** or **Fail** after comparing the evidence with the case expectations. Keep unperformed cases **Pending**. In this log, **Pass** is a test status. In a skill output, **Pass** can be a scouting recommendation.

## Case results

| ID | Objective | Actual Results | Pass/Fail Status |
|---|---|---|---|
| AS-01 | Full Analysis | Manually tested by the project owner. Case-level results unreported. | Pending |
| AS-02 | Score Only | Manually tested by the project owner. Case-level results unreported. | Pending |
| AS-03 | Comment Only | Manually tested by the project owner. Case-level results unreported. | Pending |
| AS-04 | Tag Only | Manually tested by the project owner. Case-level results unreported. | Pending |
| AS-05 | Scoring consistency | Five observed totals. The 4-point range is within the predefined 5-point maximum. | **Pass** (total range) |
| AS-06 | English-only default | Pending | Pending |
| AS-07 | Inaccessible article | Pending | Pending |
| AS-08 | Incomplete article | Pending | Pending |
| AS-09 | Low adaptation potential | Pending | Pending |
| AS-10 | Tag vocabulary | Pending | Pending |
| AS-11 | Score calculation | Pending | Pending |

## Run evidence

Add a row for each execution, including each AS-05 run. The reported AS-05 totals are recorded in the score audit below.

| Case and run ID | Exact request and mode | Fixture text or snapshot and source URL | Access observed | Output or transcript reference | Checks and discrepancies |
|---|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending | Pending |

## Score audit

Record each formal and preliminary result used in AS-11. Include all AS-05 runs to make the consistency comparison reproducible. List the dimension scores in rubric order. Use `Unavailable` for an excluded dimension.

| Case and run ID | Six dimension scores | Reported total and maximum | Recalculated total and maximum | Reported recommendation and eligibility | Expected recommendation and eligibility |
|---|---|---|---|---|---|
| AS-05 Run 1 | Pending | 72 | Pending | Pending | Pending |
| AS-05 Run 2 | Pending | 74 | Pending | Pending | Pending |
| AS-05 Run 3 | Pending | 74 | Pending | Pending | Pending |
| AS-05 Run 4 | Pending | 76 | Pending | Pending | Pending |
| AS-05 Run 5 | Pending | 73 | Pending | Pending | Pending |
| Pending | Pending | Pending | Pending | Pending | Pending |

| AS-05 measure | Actual Results |
|---|---|
| Maximum minus minimum for each dimension | Pending |
| Mean total | 73.8 |
| Maximum minus minimum for the total | 4 points (maximum allowed 5 points) |
| Population standard deviation | 1.33 |
| Selection decision consistency | 100% |
| Recommendation tier consistency | 100% |
| Differences in supporting facts | Pending |

## Version 0.2.0 release validation

### Published release gate before the local fix

**Fail.** On 2026-12-04, an isolated, fresh Codex CLI session loaded a copy of the current skill files from the documented `.agents/skills/adaptation-scout/` layout. The CLI reported `missing YAML frontmatter delimited by ---` and excluded the skill from its advertised catalog. The first byte of `SKILL.md` is a newline, so the opening delimiter starts on line 2. The session could read the file directly, which does not exercise the registered skill. The smoke test asked whether `$adaptation-scout` was available. It supplied no article. No fixture-based v0.2.0 run was completed, and no model was recorded for a fixture run. The skill files were left as shipped to preserve the release candidate under test.

### Clean-install retest of the corrected local candidate

On 2026-12-04, the first byte of the local `SKILL.md` was changed from a newline to the opening YAML delimiter. The other bytes in the skill file matched the original. A separate temporary copy was installed using the README's relative symlink commands and tested with Codex CLI `0.173.0-alpha.4.1` in a fresh, ephemeral, read-only session with user configuration disabled.

| Check | Status | Evidence |
|---|---|---|
| Install the workspace-local skill | Pass | `.agents/skills/adaptation-scout/SKILL.md` resolved to the corrected `adaptation-scout/SKILL.md` inside the temporary copy. |
| Discover and invoke the registered skill | Pass | Codex's model-visible skill catalog listed `adaptation-scout`. A separate fresh `codex exec` session accepted `$adaptation-scout` and used the workspace registration path. It completed without a loader error or fallback. |
| Run default Full Analysis on the synthetic fixture | Pass | Reused *The Winter Clock*, a complete fictional article supplied in the prompt. The response was in English and reported `FULL_ANALYSIS`. The six scores were 13, 8, 8, 12, 18, and 9, totaling 68/100. It returned **Consider**, placed the article below the 70/100 selection threshold, and suggested a scripted feature film. |
| Check the reader comment and tags | Pass | The result included one 102-word English paragraph with no scores, five controlled tags in their categories, and two clearly labeled suggested tags. |

This retest clears the local discovery blocker. It covers one synthetic Full Analysis smoke run, and the fixture-based AS-01–17 cases were not rerun in this retest. The published release artifact was not changed.

### Case verdicts from the earlier release validation

| ID | Expected result | Actual result | Status |
|---|---|---|---|
| AS-01 | Default Full Analysis with source information, six scores, recommendation, reader comment, and tags. | The activation smoke test failed. No Full Analysis output was generated from fixture A. | Blocked |
| AS-02 | Six justified scores and a recommendation in Score Only, with comment and tags omitted. | No registered-skill Score Only output was generated. | Blocked |
| AS-03 | One professional English paragraph of approximately 80–120 words, with no numerical score or tags. | No registered-skill comment was generated. | Blocked |
| AS-04 | Categorized, supported tags with suggested additions labeled and scoring and comment omitted. | No registered-skill tag output was generated. | Blocked |
| AS-05 | Five identical-condition runs, per-dimension spread ≤2, total spread ≤5, consistent tier, eligibility, and supporting facts. | No fresh v0.2.0 runs. Historical five-run spread was 4, mean 73.8, and population SD 1.33. The historical totals all map to Recommend and Qualifies. Per-dimension spread and supporting facts are unavailable. | Blocked |
| AS-06 | English generated output for a non-English request and source, with original source identifiers preserved. | The instructions specify English, but no registered-skill output was generated from fixture B. | Blocked |
| AS-07 | `INSUFFICIENT_CONTENT`, known metadata, an English request for source text, and no numerical recommendation. | No registered-skill run with a URL whose behavior matches fixture C. | Blocked |
| AS-08 | `PRELIMINARY_ANALYSIS` with five dimensions totaling out of 70, compared with 49/70. | The schema accepted the 48/49 boundary cases. No runtime output was generated from fixture D. | Blocked |
| AS-09 | Complete low-potential brief receives a formal score below 70, with a matching tier and no forced format. | No registered-skill output was generated from fixture E. | Blocked |
| AS-10 | Approximately 6–12 supported, non-duplicative English tags in the correct categories. | No registered-skill tag output was generated for vocabulary review. | Blocked |
| AS-11 | Recalculate the dimension sums and confirm maxima, tiers, and selection thresholds for the four prerequisite outputs. | The schema boundary checks passed. Outputs from AS-01, AS-02, AS-08, and AS-09 were unavailable for the arithmetic audit. | Blocked |
| AS-12 | Mixed Markdown batch contains all four articles, the eight summary columns, ranked formal results, and separate preliminary and insufficient groups. | Neither registered-skill batch run was completed. | Blocked |
| AS-13 | Comment Only and Tag Only batches preserve input order and omit scoring. | Neither registered-skill batch run was completed. | Blocked |
| AS-14 | One TSV row with the 17 default columns, semicolon-separated tags, a compliant comment, and blank unavailable cells. | The checked-in synthetic TSV passed header, row width, row count, and comment-length checks. No runtime TSV was generated. | Blocked |
| AS-15 | Custom TSV order, two aligned rows, flattened title, escaped formula-like text, blank out-of-mode fields, and no formula execution in Sheets. | No runtime TSV was generated and no live paste was performed. | Blocked |
| AS-16 | Four single-article JSON outputs parse and validate, with the selected mode, appropriate `null` values, and English generated content. | The schema and stored synthetic JSON passed Draft 2020-12 validation. No runtime JSON was generated. | Blocked |
| AS-17 | Mixed batch JSON validates, orders formal scores before preliminary and insufficient results, and represents evidence gaps accurately. | The schema rejected a scored insufficient-content article. No runtime mixed batch JSON was generated. | Blocked |

### Independent checks completed

- **Pass:** `jsonschema` 4.26.0 `Draft202012Validator.check_schema` accepted the bundled schema. The validator with format checking accepted `examples/structured-output.json`. Synthetic mutations exercised the ten formal tier edges (0, 59, 60, 69, 70, 79, 80, 89, 90, 100), the 48/49 preliminary boundary, mismatched selection labels, an invalid preliminary maximum, and the insufficient-content scoring restriction. These checks test the declared contract. JSON Schema does not sum the dimensions, so a runtime arithmetic audit remains required.
- **Pass:** The checked-in `examples/sheet-ready.tsv` contains the 17 headers in the documented order and one data row with 17 cells. Its reader comment falls within the expected word count. Formula execution in a spreadsheet was not exercised.
- **Pass, historical total-range check only:** Recalculated the original five totals, `72, 74, 74, 76, 73`. The test plan now specifies five independent runs and retains the original tolerances and acceptance checks. The 0.1.1 runs do not supply a 0.2.0 verdict.

### Manual completion instructions

1. Install the corrected candidate using the README instructions and start a fresh Codex conversation. Confirm that `adaptation-scout` appears in the skill selector before starting fixture runs.
2. Capture fixtures A–E as specified in the test plan. For C, open the exact URL in the test runtime and verify that it exposes at most the headline and metadata. If it exposes the article body, choose a different genuinely restricted URL. For D, supply only the labeled excerpt and published metadata. Ensure the same runtime cannot retrieve the full source and that the excerpt supports all five included dimensions. Keep licensed or private source captures outside version control.
3. Run AS-01–17 with the corresponding prompts and modes in the test plan. Use a fresh conversation each time, keep fixture inputs fixed, and save the model, exact prompt, access outcome, and transcript reference. For AS-05, save all six scores, justifications and cited facts, total, tier, and eligibility for each of five runs. Compute all spreads and check agreement. For AS-06, AS-07, AS-13, and AS-16 use the specified foreign-language inputs where applicable. Inspect all generated fields and messages for English, allowing original titles, names, and URLs to retain their source form.
4. For AS-15, supply fixture C and a pasted test article. Set its title to `=1+1`, followed by a literal tab, `night`, a line break, and `ferry`. Request `Score Only` in Sheet-Ready format with `Article Title`, `Source URL`, `Adaptation Score`, `Reader Comment` in that order. Confirm the title cell in raw TSV starts with an ASCII apostrophe and contains `=1+1 night ferry` on one line. Confirm both data rows have four cells and the inaccessible article's score and both reader comments are blank. Copy the raw TSV into a blank Google Sheet starting at A1. In a spare cell, enter `=ISFORMULA(A2)` (or use A3 if that is the title's row). Require `FALSE` and visible title text with the leading `=` rather than an evaluated value or formula error. Record the raw TSV, row alignment, visible title, and formula check.
5. For AS-16 and AS-17, save each response exactly as received to a local JSON file. With `jsonschema` installed in a temporary environment, run `Draft202012Validator.check_schema(schema)` and `Draft202012Validator(schema, format_checker=Draft202012Validator.FORMAT_CHECKER).validate(instance)` after parsing both files with Python `json.load`. Verify mode-specific `null` fields, input coverage, scoring order, English prose, and the arithmetic against the existing rubric. Record any parser or schema error and its field path as a failure.
