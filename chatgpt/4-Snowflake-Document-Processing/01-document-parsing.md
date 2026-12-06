# 4.1 Read a document by page or field

[Domain index](readme.md) · [Snowflake practice](practice/01-document-parsing.md)

## Choose the output your next step needs

| Need | Operation | What comes back |
| --- | --- | --- |
| Read text from a scan | `AI_PARSE_DOCUMENT` in OCR mode | Recognized text suitable for keyword checks or plain-text processing |
| Keep headings and table structure | `AI_PARSE_DOCUMENT` in LAYOUT mode | Markdown that can preserve section and table relationships |
| Turn a document into business fields | `AI_EXTRACT` with a response format | A structured response with keys you select, such as invoice ID and total due |

**Page handling** · Set `page_split` to return one item per page on supported formats. This is useful for citations. To select specific pages, the current API supports `page_filter` or `FL_FILTER_PAGES`. The guide calls out “page_limit.” Use a documented selector when writing SQL.

With `page_filter`, indexes start at zero and the end is exclusive. `{'start': 0, 'end': 1}` selects the first page. In split output, read `pages[].content` and keep each original page index.

**Field questions** · “What is the final total due including shipping, expressed as a number?” gives better guidance than “Find the amount.” A schema controls field shape. Reconcile the value against the source and line items.

**Snowflake documentation** · [AI_PARSE_DOCUMENT arguments and output](https://docs.snowflake.com/en/sql-reference/functions/ai_parse_document) · [AI_EXTRACT](https://docs.snowflake.com/en/sql-reference/functions/ai_extract) · [Page selection](https://docs.snowflake.com/en/sql-reference/functions/fl_filter_pages)
