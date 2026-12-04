# StoryLens

AI-powered IP scouting and narrative adaptation evaluation for scripted film and television development.

## Project Overview

StoryLens helps development teams, producers, and story scouts assess whether a nonfiction article merits a closer look as a scripted feature or series. Its `adaptation-scout` skill turns a publisher URL or supplied article text into an evidence-based assessment, with options for a first-pass score, reader coverage, and catalog tags. The current version is **0.2.1**. See the [changelog](CHANGELOG.md).

## Problem Statement

Early-stage scouting involves comparing stories with different levels of reporting, character detail, and public exposure. A compelling headline can draw attention while leaving the central conflict, character agency, or outcome unclear. StoryLens gives readers a common rubric and records uncertainties so a team can compare candidates and decide which stories warrant deeper research.

## Key Features

- **Source-aware assessment.** Prioritizes original publishers, records evidence gaps, and supports preliminary analysis when the source is incomplete.
- **Explainable scoring.** Uses six weighted dimensions and a concise justification for each score.
- **Development coverage.** Produces a professional reader comment, a suggested screen format where supported, and standardized genre, theme, subject, character, and format tags.
- **Single and batch intake.** Accepts publisher URLs, separately labeled article texts, or a mix.
- **Three output formats.** Provides Markdown for review, Sheet-Ready TSV for tracking, and structured JSON for downstream tools.

## How It Works

The skill validates each source, checks which conclusions the available evidence supports, and applies the selected mode. It defaults to English for generated output while preserving original titles, proper names, and source URLs.

```mermaid
flowchart TD
    A[Article URLs or pasted texts] --> B[Validate each source independently]
    B --> C{Evidence sufficient for the requested work?}
    C -->|Yes| D[Apply the selected operating mode]
    C -->|Partly| E[Produce supported results and disclose gaps]
    C -->|No| F[Record missing information and request source text]
    D --> G[Assemble single or batch results]
    E --> G
    F --> G
    G --> H[Render Markdown, Sheet-Ready TSV, or JSON]
```

See the [article validation guide](adaptation-scout/references/article-validation.md) for the evidence requirements.

## Scoring Methodology

In scoring modes, the skill assigns integer points and explains each score using the available reporting. A formal score sums all six dimensions to a maximum of 100 points.

| Dimension | Points | What it evaluates |
|---|---:|---|
| Dramatic Conflict | 20 | Stakes, opposition, escalation, and difficult choices |
| Character Arc | 10 | Motivation, agency, personal stakes, and transformation |
| Visual Potential | 10 | Scenes, settings, actions, and relationships that can play on screen |
| Originality | 20 | Distinctiveness of the premise, characters, and circumstances |
| Narrative Completeness | 30 | Reporting depth, chronology, turning points, and outcomes |
| Rights and Market Competition | 10 | Public exposure and apparent competition for adaptation rights |

| Formal score | Recommendation |
|---|---|
| 90–100 | Exceptional |
| 80–89 | Strong Recommend |
| 70–79 | Recommend |
| 60–69 | Consider |
| 0–59 | Pass |

Formal scores of **70/100 or above** qualify for scouting. When narrative completeness is the only dimension that cannot be evaluated, StoryLens reports a **preliminary score out of 70** with a provisional reference threshold of **49/70**. If additional dimensions lack sufficient evidence, the skill withholds a numerical recommendation. See the [full scoring rubric](adaptation-scout/references/scoring-rubric.md).

## Installation Guide

StoryLens is packaged as an instruction-based skill. For local use, open a copy of this repository in a Codex environment with skill support. From the repository root, register the skill for that workspace by creating a symlink on a system that supports symbolic links.

```sh
mkdir -p .agents/skills
ln -s ../../adaptation-scout .agents/skills/adaptation-scout
```

If the path already exists, check that it points to the intended skill before proceeding. Start Codex from the repository root and select `adaptation-scout` with `$` or `/skills`. Restart Codex if the skill does not appear. Keep the entire skill directory together so its relative references resolve. [Codex skill discovery documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Quick Start

Invoke `$adaptation-scout` and supply a publisher URL or the text of a nonfiction article. Include the original title, byline, date, and source URL when available. Omit the mode and output format for Full Analysis in Markdown. When URL access is restricted or unavailable, supply article text you can share.

## Operating Modes

| Mode | Output |
|---|---|
| **Full Analysis** | Source information, scores and recommendation where supported, reader comment, categorized tags, and relevant development risks and gaps |
| **Score Only** | Source information, scoring justifications, totals, recommendation, and relevant uncertainties |
| **Comment Only** | A professional reader comment of approximately 80–120 words by default, covering the strongest adaptation opportunity and a material limitation |
| **Tag Only** | Supported genre, theme, subject, character, and format tags, with suggested additions clearly labeled |

The [reader comment guide](adaptation-scout/references/comment-guide.md) and [tag taxonomy](adaptation-scout/references/tag-taxonomy.md) define the standards for those outputs.

## Batch Analysis

List URLs on separate lines or label pasted articles individually. The selected mode applies to each article. In scoring modes, formal scores appear in descending order, followed by preliminary results and articles without reliable scores. Comment Only and Tag Only preserve input order. If a source is inaccessible, the skill records that limitation and continues with the rest of the batch. [Batch processing guide](adaptation-scout/references/batch-processing.md)

## Output Formats

| Format | Intended use | What it returns |
|---|---|---|
| **Markdown** | Reading and sharing development coverage | The default format. Scoring batches include a summary and per-article detail. |
| **Sheet-Ready** | Pasting results into Google Sheets | TSV with one row per article, 17 default columns, support for custom columns, blank unavailable values, and formula-like cells escaped as text. |
| **JSON** | Passing results to another tool | A raw JSON object with an `articles` array for both single and batch requests, `null` for unavailable values, and a Draft 2020-12 schema. |

See the [output template](adaptation-scout/assets/output-template.md), [Sheet-Ready guide](adaptation-scout/references/sheet-export.md), [JSON guide](adaptation-scout/references/json-output.md), and [JSON schema](adaptation-scout/assets/output-schema.json).

## Example Usage

Replace the bracketed placeholders with your source material. These prompts illustrate the available workflows.

**Single article in the default format**

```text
$adaptation-scout
Evaluate this article for scripted film and television adaptation.
[publisher URL]
```

**Batch shortlist for Google Sheets**

```text
$adaptation-scout
Use Score Only mode and return Sheet-Ready output with these columns:
Article Title, Adaptation Score, Score Type, Selection Status, Source URL

[first publisher URL]
[second publisher URL]
```

**Structured tags from pasted text**

```text
$adaptation-scout
Use Tag Only mode and return JSON.

[article title, source details, and pasted article text]
```

## Project Structure

```text
.
├── README.md
├── CHANGELOG.md
├── adaptation-scout/
│   ├── SKILL.md
│   ├── assets/
│   │   ├── output-schema.json
│   │   └── output-template.md
│   └── references/
│       ├── article-validation.md
│       ├── batch-processing.md
│       ├── comment-guide.md
│       ├── json-output.md
│       ├── scoring-rubric.md
│       ├── sheet-export.md
│       └── tag-taxonomy.md
└── tests/
    ├── evaluation-results.md
    └── test-cases.md
```

## Testing and Evaluation

The version **0.1.1** evaluation log records five scoring runs and manual checks of all four modes by the project owner. The mode checks have no recorded case-level verdicts.

| Recorded scoring measure | Result |
|---|---|
| Run totals | 72, 74, 74, 76, 73 |
| Mean | 73.8 |
| Range | 4 points |
| Population standard deviation | 1.33 points |
| Selection decision consistency | 100% across the five runs |
| Recommendation tier consistency | 100% across the five runs |

The log marks the total-range check as passed against the predefined five-point maximum. Per-dimension spread and differences in supporting facts remain pending. Version **0.2.0** introduced batch, Sheet-Ready, and JSON workflows.

The **0.2.1** patch corrects a YAML frontmatter issue that prevented Codex from discovering the skill. A fresh Codex session successfully discovered and invoked the corrected local candidate before the version bump and completed Full Analysis of a synthetic article. The full AS-01–17 regression suite remains pending on the patch. See the [test suite](tests/test-cases.md) and [evaluation log](tests/evaluation-results.md).

## Limitations

- **Source access.** URL analysis depends on the runtime's ability to retrieve the article. Restricted or incomplete sources may require supplied text or a preliminary assessment.
- **Model variability.** Scores and prose can vary with the model, source material, and available context. The recorded five-run result describes a single consistency exercise.
- **Editorial and rights review.** Scores support first-pass triage. Confirm source claims and investigate chain of title, rights availability, and legal or ethical considerations before development decisions.
- **Export verification.** The bundled schema and synthetic JSON example passed Draft 2020-12 validation. Validation of JSON generated by the skill and a live Google Sheets formula-safety check remain pending.

## Future Roadmap

Proposed work includes the following items.

- Complete the pending batch and export cases, including a live spreadsheet paste check and schema validation of generated JSON.
- Build a reusable evaluation set across genres and source-access conditions, with reviewer judgments for score calibration.
- Explore a searchable shortlist that preserves source provenance, reviewer notes, and score history.
