# StoryLens Adaptation Scout Evaluation Results

Historical observations for skill version 0.1.1 and pending cases for version 0.2.0. See [test cases and expected behavior](test-cases.md).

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

## Version 0.2.0 manual cases

| ID | Objective | Actual Results | Pass/Fail Status |
|---|---|---|---|
| AS-12 | Mixed-evidence Markdown batch | Pending | Pending |
| AS-13 | Non-scoring batch modes | Pending | Pending |
| AS-14 | Single-article Sheet-Ready export | Pending | Pending |
| AS-15 | Custom batch TSV and formula safety | Pending | Pending |
| AS-16 | Single-article JSON across modes | Pending | Pending |
| AS-17 | Mixed-evidence JSON batch | Pending | Pending |
