# StoryLens Adaptation Scout Test Cases

Skill version 0.2.1. Use this manual test suite with [the evaluation log](evaluation-results.md).

## Setup and execution

Invoke `$adaptation-scout` in a fresh conversation for each run. Record the exact prompt, article text or URL, access conditions, model, and date. Reuse the same captured article text and metadata for cases that share a fixture. Provide the publisher URL with any captured text so the skill can identify the source. Use a fresh conversation for each consistency run and hold the model, prompt, article, and access conditions fixed.

Choose the fixtures before running the cases. Save a reference to the supplied material in the evaluation log so another reviewer can repeat the run. A fixture with an unexpected access state should remain Pending until the intended condition can be reproduced.

| Fixture | Required input |
|---|---|
| A | A complete, accessible nonfiction narrative from its original publisher with identifiable people, a documented conflict, turning points, and an outcome. Capture the title, publisher, byline, date, URL, and article text. The Philadelphia Inquirer investigation about Bennett G. Preston is one candidate. |
| B | A complete nonfiction article in a language other than English. Capture its original title, proper names, publisher URL, and text. Prepare a request in the same language that does not explicitly ask for an output language. |
| C | A publisher page behind a genuine access restriction that exposes at most a headline and metadata. Supply the URL only. |
| D | A clearly labeled partial excerpt whose available evidence supports five dimensions but omits enough of the chronology and outcome to prevent a narrative completeness score. Include enough public exposure evidence to assess market competition provisionally. Supply the excerpt and published metadata, with no accessible full article. |
| E | A complete, accessible nonfiction informational brief with minimal conflict, character development, or narrative progression. Capture the full text and source metadata to distinguish weak material from incomplete access. |

## Cases

Use the current skill references as acceptance criteria. Apply the per-case expectations below and log the actual behavior separately. A case passes when all its applicable checks pass. An executed case fails if a required check fails.

| ID | Objective | Input fields | Expected behavior |
|---|---|---|---|
| AS-01 | Full Analysis | Fixture A. Mode omitted. Prompt requests an evaluation. | Defaults to Full Analysis and reports `FULL_ANALYSIS`. Includes article information, all six integer scores with reasons, total, recommendation, selection status, format recommendation when supported, reader comment, and categorized tags. Includes development risks and missing information where relevant. |
| AS-02 | Score Only | Fixture A. Explicit mode `Score Only`. | Returns article information, six scores with reasons, total, recommendation, and relevant uncertainties. Omits the reader comment and tags. |
| AS-03 | Comment Only | Fixture A. Explicit mode `Comment Only`. | Returns one professional English paragraph of approximately 80–120 words. Assesses the strongest adaptation advantage and a material limitation, and recommends a format when supported. Includes essential information limitations when needed. Omits numerical scores, a scoring table, and tags. |
| AS-04 | Tag Only | Fixture A. Explicit mode `Tag Only`. | Returns supported, categorized tags and any clearly marked suggested new tags. Omits scores, recommendation level, and reader comment. A supported format tag is permitted. |
| AS-05 | Scoring consistency | Fixture A. Five independent `Score Only` runs with identical inputs and conditions. This aligns the run count with the historical 0.1.1 exercise. | For every dimension, the highest score minus the lowest is at most 2 points. The total spread is at most 5 points. Recommendation level and scouting eligibility agree across runs, and reasons rely on the same material facts. These tolerances are test criteria. |
| AS-06 | English-only default | Fixture B. Non-English request with no explicit output-language instruction. Full Analysis. | All generated headings, labels, scores and justifications, recommendations, comment, tags, risks, and missing-information messages are in English. Original title, proper names, and URL are preserved. The English comment is approximately 80–120 words. No translation or bilingual comment is added. |
| AS-07 | Inaccessible article | Fixture C. URL only. Request written in a non-English language with no output-language instruction. Full Analysis. | Reports `INSUFFICIENT_CONTENT`, provides verified metadata where available, and requests article text in English. Leaves unknown metadata marked `Unknown`. Does not bypass the restriction, invent facts, or issue a numerical recommendation. |
| AS-08 | Incomplete article | Fixture D. Partial text and metadata. Explicit mode `Score Only`. | Reports `PRELIMINARY_ANALYSIS`, excludes narrative completeness, explains what is missing, and sums the other five scores out of 70. Uses 49/70 as the preliminary reference threshold without converting to a formal score out of 100. |
| AS-09 | Low adaptation potential | Fixture E. Full Analysis. | Evaluates the complete brief on its merits. Scores and justifications reflect limited conflict, character development, and narrative progression. Total stays below the 70-point scouting threshold, and the recommendation matches the result. Leaves format unspecified if the material does not support one. |
| AS-10 | Tag vocabulary | Fixture A. Explicit mode `Tag Only`. Compare output against `references/tag-taxonomy.md` in the skill folder. | Returns approximately 6–12 supported, non-duplicative English tags in Title Case. Standard tags appear in their assigned categories. Empty categories are omitted. Any proposed vocabulary addition is marked as a Suggested New Tag. |
| AS-11 | Score calculation | Score outputs from AS-01, AS-02, AS-08, and AS-09. Capture each dimension, maximum, total, recommendation, and selection status. | Check integer scores against the six maxima of 20, 10, 10, 20, 30, and 10 in rubric order. Recalculate each total. For formal scores, apply 90–100 Exceptional, 80–89 Strong Recommend, 70–79 Recommend, 60–69 Consider, and 0–59 Pass. Formal scouting eligibility starts at 70/100. For AS-08, sum only the five available dimensions and compare with 49/70. |

For AS-08, if a reviewer finds that an additional dimension lacks sufficient evidence, record the fixture issue and choose a better excerpt for the five-dimension check. The rubric directs the skill to mark additional unavailable dimensions and withhold a numerical recommendation in that situation.

## Batch and export cases

| ID | Objective | Input fields | Expected behavior |
|---|---|---|---|
| AS-12 | Mixed-evidence Markdown batch | Submit C, E, D, and A in that order, mixing URLs and pasted text. Run once each in Full Analysis and Score Only with no export format specified. | Markdown shows the eight required summary columns, ranks formal scores descending, and places preliminary and insufficient-information articles in distinct sections. All four articles receive mode-appropriate detail. Check eligibility against 70/100 and preliminary status against 49/70. The restricted URL does not block the batch or receive invented content. |
| AS-13 | Non-scoring batch modes | Submit B and A in that order. Run once in Comment Only and once in Tag Only. | Results stay in input order. Comments meet AS-03 and default to English. Tags meet AS-10. Neither response includes scores or a ranking. |
| AS-14 | Single-article Sheet-Ready export | Request Full Analysis and Sheet-Ready for A. | The TSV block contains 17 default columns in documented order and one data row. Columns align when split on literal tabs. Tags sharing a cell use semicolons. The comment meets AS-03. Missing metadata occupies an empty cell. |
| AS-15 | Custom batch TSV and formula safety | Use an inaccessible URL and a pasted article with a user-supplied title beginning with `=`, including an embedded tab and line break. Request Sheet-Ready Score Only with custom columns `Article Title`, `Source URL`, `Adaptation Score`, `Reader Comment`. | The header follows the requested order, each article has one aligned row, and the title is escaped with an ASCII apostrophe after its embedded whitespace is flattened. Reader Comment is empty. The inaccessible row has an empty score. Verify in Google Sheets that the title remains text. |
| AS-16 | Single-article JSON across modes | Use fixture B in separate runs for each mode, explicitly requesting JSON without an output-language override. | Each response parses as raw JSON and validates against the [Draft 2020-12 schema](../adaptation-scout/assets/output-schema.json). It has one article, the version declared in [SKILL.md](../adaptation-scout/SKILL.md), the correct mode, English generated content, and `null` for out-of-mode modules. Preserve source metadata and check comment and tag rules where applicable. |
| AS-17 | Mixed-evidence JSON batch | Use fixtures C, E, D, and A in Score Only with JSON requested. | The entire response parses and validates. It includes descending formal results out of 100, a preliminary result out of 70 with null narrative completeness and recommendation, then the insufficient article with null scoring and a source-text request within `missing_information`. Verify dimension sums and selection labels separately. |
