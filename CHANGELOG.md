# Changelog

## 0.2.1

- Fixed Codex skill discovery by removing the leading blank line before the YAML frontmatter in `adaptation-scout/SKILL.md`.
- Verified the fix on the corrected local candidate in a separate temporary installation. A fresh Codex session discovered and invoked the registered skill and completed Full Analysis of a synthetic article, including scoring, a recommendation, a reader comment, and tags.
- The smoke test passed before the version bump. The full AS-01–17 regression suite, live Google Sheets formula-safety check, and schema validation of generated JSON remain pending. See the [evaluation log](tests/evaluation-results.md).

## 0.2.0

- Added batch analysis in all four modes. Scoring batches rank formal results and group preliminary and insufficient-information results separately.
- Added optional Sheet-Ready TSV with custom columns and spreadsheet formula protection.
- Added optional raw JSON for single and batch analysis, backed by a Draft 2020-12 schema.
- Clarified which formatting rules apply to Markdown and structured exports. Added regression cases for the new features.

## 0.1.1

- Established English as the default across the four operating modes and documented the validation, scoring, comment, and tag output expectations in the manual test suite.
- Recorded the project owner's manual mode checks and observed scoring consistency results.

## 0.1.0

- Initial StoryLens adaptation-scout baseline for evaluating nonfiction articles for scripted film and television, with scoring, reader comments, and categorized tags.
