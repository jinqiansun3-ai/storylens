
# StoryLens Output Template

Use the following structure for Full Analysis.

---

# Article Information

- Title:
- Publisher:
- Author:
- Publication Date:
- Source URL:
- Analysis Status:

# Adaptation Potential Score

| Dimension | Score | Maximum | Justification |
|---|---:|---:|---|
| Dramatic Conflict | | 20 | |
| Character Arc | | 10 | |
| Visual Potential | | 10 | |
| Originality | | 20 | |
| Narrative Completeness | | 30 | |
| Rights & Market Competition | | 10 | |
| Total | | 100 | |

# Recommendation

- Total Score:
- Recommendation Level:
- Selection Status:
- Suggested Adaptation Format:

# Reader Comment

Write the professional reader comment here.

# Tags

- Genre:
- Theme:
- Subject:
- Character:
- Format:

# Development Risks

Identify the most important limitations
and development risks.

# Missing Information

Identify missing evidence and uncertainties.

---

## Output Rules

- Apply the skill's English default to every heading, field label, and generated text, including validation and missing-information messages.
- Preserve original article titles, proper names, and source URLs as needed for accurate attribution.
- Keep tag values in English.
- Follow the reader comment guide for length and explicitly requested translations or bilingual comments.
- Clearly distinguish facts from interpretation.
- Mark unknown information as Unknown.
- Omit irrelevant or empty optional sections.
- Do not fabricate missing information.

## Preliminary Analysis

If only preliminary scoring is possible:

- Clearly label the result as preliminary.
- Exclude unavailable scoring dimensions.
- Use the correct maximum possible score.
- Do not present a preliminary score as final.
- Explain what information is missing.

## Insufficient Content

If reliable scoring is impossible:

- Do not force numerical scores.
- Explain the information limitation.
- Request additional source material.

## Mode-Specific Output

For Score Only:

Return article information, scoring,
recommendation, and relevant uncertainties.

For Comment Only:

Return the reader comment and any essential
information limitations.

For Tag Only:

Return the categorized tags and any
suggested new tags.

Do not generate unrequested modules.

## Batch Output

For Full Analysis and Score Only, begin with a **Batch Summary**. Repeat this table under each applicable heading, **Fully Scored Articles**, **Preliminary Scores**, and **Insufficient Information**. Include only groups with articles.

| Article Title | Publisher | Publication Date | Adaptation Score | Recommendation | Selection Status | Suggested Format | Source URL |
|---|---|---|---|---|---|---|---|

- **Fully Scored Articles** lists formal scores as `N/100` in descending order with the rubric recommendation and selection status.
- **Preliminary Scores** lists `N/70 (Preliminary)` with `Pending formal score` as the recommendation and the provisional selection status from the batch guide.
- **Insufficient Information** uses `Unavailable` for the score and `Not assessed` for recommendation and selection status.
- Use `Unknown` for missing source metadata and `Undetermined` when a suggested format is unsupported. Identify untitled inputs in their detailed sections by input position, and use the same identifier in the summary when needed to distinguish them.

After the summary, use a heading for each article and repeat the existing per-article structure for the selected mode. Explain limitations in the affected article's section and identify any information needed to complete it. For Comment Only and Tag Only, start directly with the article sections and apply the existing mode-specific output rules.

## Sheet-Ready Output

When requested, use the [Sheet Export](../references/sheet-export.md) schema and return a single paste-ready TSV block with a header and one data row per article. The selected operating mode determines which analysis fields can be populated. Use the user's column list and order when supplied. Include the regular analysis layout alongside the TSV only if the user requests both formats.

## JSON Output

When requested, return one JSON object conforming to [output-schema.json](output-schema.json). Use the same envelope for a single article and a batch, with one result per article in `articles`. Follow the [JSON Output guide](../references/json-output.md) for nullable fields, mode-specific content, and score handling. Return the object as raw JSON.


