# Lab 4.4 · Diagnose a failed file and test a repair

[Study note](../04-diagnosis-and-tuning.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

Begin with [the staged two-page invoice](prepare-file.md). Ask for a page range entirely outside the file. This is a diagnostic call with error details enabled.

~~~sql
SELECT AI_PARSE_DOCUMENT(TO_FILE('@lab_docs','invoice-1042.pdf'),
  {'mode':'LAYOUT','page_filter':[{'start':8,'end':9}]}, TRUE) AS diagnostic;
~~~

Inspect `error` and `value`. If your account raises a statement error instead, inspect its query ID in Query History. Verify the input exists before changing the prompt.

~~~sql
LIST @lab_docs PATTERN='.*invoice-1042[.]pdf';
SELECT GET_PRESIGNED_URL(@lab_docs,'invoice-1042.pdf',60) AS preview_url;
~~~

Correct the range to the second page. Inspect the page object and the original index.

~~~sql
WITH repaired AS (
  SELECT AI_PARSE_DOCUMENT(TO_FILE('@lab_docs','invoice-1042.pdf'),
    {'mode':'LAYOUT','page_filter':[{'start':1,'end':2}]}, TRUE) AS r
)
SELECT r:error::STRING AS error, r:value:pages[0]:index::INT AS source_index,
       r:value:pages[0]:content::STRING AS policy
FROM repaired;
~~~

**Check** · Expect a null error, source index 1 and the 14-day and 30-day rules. Restoring the right page fixed the input. A new model would not address the original error.

**Tuning decision** · For a harder collection, save baseline values and gold answers per field. Improve the prompt on a development subset, then score untouched invoices. Consider training only if the same errors persist across enough representative examples.
