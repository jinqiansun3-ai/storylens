# Sheet Export

Sheet-Ready is an optional TSV format for Google Sheets. Apply the selected operating mode to each article before exporting. Use English for generated content and default headers, following the skill's existing language rules for comments, tags, titles, and proper names.

## Columns

Use these headers in order by default.

1. Article Title
2. Publisher
3. Publication Date
4. Author
5. Source URL
6. Adaptation Score
7. Score Type
8. Recommendation
9. Selection Status
10. Suggested Format
11. Reader Comment
12. Genre Tags
13. Theme Tags
14. Subject Tags
15. Character Tags
16. Format Tags
17. Development Risks

When the user supplies a column list, use those headers in that order. Populate custom columns with supported metadata or findings from the selected mode. Leave unavailable, unsupported, or out-of-mode values empty. Apply the same cell rules to custom headers and values.

## Map results to rows

- Include one row for every article, including inaccessible or insufficiently documented articles. Use known metadata and leave missing values empty. Where appropriate, use a requested limitations column or the Full Analysis Development Risks column to record the information gap.
- In scoring modes, use a numeric total in Adaptation Score and `Formal (out of 100)` or `Preliminary (out of 70)` in Score Type. Use the rubric's recommendation and selection status for formal scores. For preliminary scores, leave Recommendation blank and use the batch guide's provisional selection labels. Leave all four scoring fields empty when no reliable score is available.
- For scoring batches, follow [Batch Processing](batch-processing.md) for row order. Place ranked formal results first, preliminary results second, and articles without a reliable score last. Score Type and empty scoring cells distinguish the groups within the single table. For Comment Only and Tag Only, preserve input order.
- Keep Reader Comment empty in modes that omit comments. When present, follow the [Reader Comment Guidelines](comment-guide.md), including one cohesive paragraph of approximately 80–120 words in English by default and no numerical scores.
- Use existing tag categories and vocabulary in modes that include tags. Separate multiple tags in a cell with a semicolon and a space. Keep Development Risks empty in modes that omit development risks.

## Serialize cells safely

1. Replace internal tabs and line breaks, including CRLF, CR, LF, and Unicode line and paragraph separators, with spaces. Trim surrounding whitespace. Leave an empty cell as an empty string.
2. For every nonempty cell, including headers, check its first meaningful character after any leading whitespace or invisible control or format characters. If it is `=`, `+`, `-`, or `@`, prefix the entire cell with a literal ASCII apostrophe (`'`) so Google Sheets treats it as text. Apply this to source text, URLs, generated values, and custom fields as needed. Use plain URL text for Source URL and preserve the apostrophe in the TSV.
3. Join cells with literal tabs and rows with line breaks. Preserve empty cells, including trailing ones. Emit the header and rows in one fenced code block as raw TSV. Use only cell data inside the block, with no Markdown table syntax, separator rows, or prose. Choose a fence longer than any backtick run in the data.
4. Verify that each row has the same number of cells as the header, that the data row count matches the article count, and that every formula-like cell has been escaped. If an access limitation needs a request for more source material and there is no applicable column, place the request outside the TSV block.
