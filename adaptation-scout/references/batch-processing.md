# Batch Processing

## Identify the articles

Accept multiple article URLs, separately identifiable article texts, or a mix in one request. Treat a URL supplied as the source of a pasted article as part of that article. If an input cannot be identified or separated reliably, ask for clarification for that input and continue with the identifiable articles.

Apply the requested operating mode to the batch. Default to Full Analysis. Apply the skill's English default to all batch output and preserve original titles, proper names, and source URLs.

## Evaluate each article

Validate each article independently using [Article Validation](article-validation.md). Base each result on evidence for that article. Record access or evidence limitations for the affected article, request missing text when needed, and continue evaluating the others. Respect access restrictions and never invent inaccessible content or missing metadata.

- **Full Analysis** includes scoring and recommendation where supported, a reader comment, and tags using the existing guides.
- **Score Only** includes article information, scoring and recommendation where supported, and relevant uncertainties.
- **Comment Only** includes a reader comment and essential information limitations for each article.
- **Tag Only** includes supported categorized tags and any clearly marked suggested new tags for each article. If evidence is insufficient to assign tags, state what is missing.

Use the existing [scoring rubric](scoring-rubric.md) for every article in a scoring mode. Apply its weights, thresholds, and preliminary scoring rules independently. Validation status describes access and evidence. Placement in the batch summary depends on whether a formal score, a preliminary score, or no reliable score can be produced under the rubric.

## Assemble the response

In scoring modes, rank formal scores out of 100 from highest to lowest, preserving input order for ties. Mark formal scores of 70 or above as **Qualifies** and lower formal scores as **Does not qualify**. Put preliminary scores out of 70 next. Apply the 49/70 preliminary reference threshold and label the selection status **Provisional — meets reference threshold** or **Provisional — below reference threshold**. Put articles without a reliable score last. Preserve input order within both unranked groups.

Use the [output template](../assets/output-template.md) for Markdown summary tables and per-article sections. For Sheet-Ready or JSON, use the selected format's guide for serialization and limitations. In Comment Only and Tag Only, preserve input order. Before returning, verify that every article is accounted for and that any summary agrees with the per-article results.
