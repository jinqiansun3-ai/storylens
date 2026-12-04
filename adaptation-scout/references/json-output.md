# JSON Output

Use this optional format when the user requests JSON. Return one raw JSON object conforming to [output-schema.json](../assets/output-schema.json). Use double-quoted keys and strings, escape string contents as JSON requires, and omit trailing commas. Include no Markdown fences or prose outside the object.

## Envelope and article order

- Set `skill_version` to the current version in `SKILL.md` and `operating_mode` to the selected mode. Both single and batch requests use the `articles` array, with one object per article.
- In scoring modes, order results as in [Batch Processing](batch-processing.md). Place formal scores first in descending order, preliminary scores next, and articles without a reliable score last. Preserve input order for ties and within unranked groups. Comment Only and Tag Only preserve input order.
- Include metadata and source validation for each article, even when content is insufficient. Use `null` for unavailable values. Use the existing source validation statuses and describe material access or evidence limitations in `source_validation.notes`. Put requests for missing source text or other evidence in `missing_information` for the affected article.
- Use English by default and preserve source metadata and URLs as supplied or verified. Apply existing rules for comments, tags, and explicitly requested translations.

## Mode-specific fields

- **Full Analysis** includes supported scoring, suggested adaptation format, reader comment, tags, and development risks.
- **Score Only** includes supported scoring and suggested adaptation format. Use `null` for reader comment, tags, and development risks. Capture relevant evidence gaps in `missing_information`.
- **Comment Only** includes the supported reader comment. Put any format recommendation in the comment and use `null` for structured scoring, suggested adaptation format, tags, and development risks.
- **Tag Only** includes supported tags. Use `null` for scoring, suggested adaptation format, reader comment, and development risks.

Follow the existing [comment guide](comment-guide.md) and [tag taxonomy](tag-taxonomy.md). When tags can be evaluated, provide all five category arrays and the `suggested_new_tags` array. Use `[]` for a category or list with no applicable entries and `null` for an unavailable or out-of-mode module. For development risks and missing information, use `[]` when assessed and none are identified.

## Scoring

- Apply the [scoring rubric](scoring-rubric.md) independently to each article. A formal score uses `formal`, a maximum of `100`, and all six dimension scores with justifications. Use the rubric's recommendation tiers and set selection status to `qualifies` at 70 or above and `does_not_qualify` below 70.
- If narrative completeness is the only dimension that cannot be evaluated, use `preliminary`, a maximum of `70`, and `null` for the narrative completeness dimension and recommendation. Use `provisional_meets_threshold` at 49 or above and `provisional_below_threshold` below 49.
- If a reliable total cannot be calculated, set `scoring` to `null` and describe the missing evidence. Source validation status describes the evidence available, while score type describes the result supported by the rubric.
- Before returning, check that the JSON parses and matches the schema. Independently verify that each total equals the sum of the available dimension scores and that the recommendation and selection status match the rubric. JSON Schema does not calculate totals.
