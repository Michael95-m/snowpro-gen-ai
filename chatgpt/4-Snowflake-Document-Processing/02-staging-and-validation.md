# 4.2 Prepare and validate staged documents

[Domain index](readme.md) · [Snowflake practice](practice/02-staging-and-validation.md)

## The document pipeline starts at the stage

1. **Land the file** in a named internal or external stage. Record path and version. A directory table exposes metadata such as size, modification time and checksum. Refresh it after upload when using manual refresh.
2. **Check input requirements** for the specific function. For example, the documented parser limits include 100 MB and 2,000 pages per file. PDF works for both parsing and extraction. Supported formats and limits can differ by function, mode and page splitting.
3. **Choose fields** to extract. Keep identifiers as strings, monetary values as fixed-point decimals, and currency separate. Preserve raw results so a failed cast can be diagnosed later.

## Acceptance rules

For an invoice, require a nonempty ID, a valid currency and a total that reconciles with the items and shipping. `TRY_TO_DECIMAL` converts malformed text to SQL NULL so the row can go to review.

**Grain** · One invoice may contain many line items. Store invoice fields at invoice grain. Flatten line items separately with a line number. Joining those items back and summing the invoice total would count the same total multiple times.

**Snowflake documentation** · [Parsing input limits](https://docs.snowflake.com/en/user-guide/snowflake-cortex/parse-document) · [Document extraction](https://docs.snowflake.com/en/user-guide/snowflake-cortex/document-extraction) · [Directory pipelines](https://docs.snowflake.com/en/user-guide/data-load-dirtables-pipeline)
