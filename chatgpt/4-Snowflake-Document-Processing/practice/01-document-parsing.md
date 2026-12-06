# Lab 4.1 · Compare OCR, layout and extraction

[Study note](../01-document-parsing.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

Begin with [the staged invoice](prepare-file.md). Use the same file for all three calls.

~~~sql
SELECT PARSE_JSON(AI_PARSE_DOCUMENT(
  TO_FILE('@lab_docs','invoice-1042.pdf'),
  {'mode':'OCR','page_filter':[{'start':0,'end':1}]}
)):pages[0]:content::STRING AS first_page_text;
~~~

Check that it contains INV-1042. The return deadline is on page 2, outside the selected range.

~~~sql
WITH doc AS (
  SELECT PARSE_JSON(AI_PARSE_DOCUMENT(TO_FILE('@lab_docs','invoice-1042.pdf'),
                  {'mode':'LAYOUT','page_split':TRUE})) AS parsed
)
SELECT p.value:index::INT AS page_index, p.value:content::STRING AS markdown
FROM doc, LATERAL FLATTEN(input=>parsed:pages) p ORDER BY page_index;
~~~

Expect two rows, indexes 0 and 1. Inspect which amount lines up with shipping and which page mentions opened books. Markdown whitespace can vary.

~~~sql
SELECT AI_EXTRACT(file => TO_FILE('@lab_docs','invoice-1042.pdf'),
  responseFormat => {
    'invoice_id':'What is the invoice identifier?',
    'total_due':'What is the final total due including shipping? Return digits and decimal point only.'
  }) AS fields;
~~~

Open `fields.response`. Check the ID and amount against the PDF. The amount due is 28.00, while the merchandise subtotal is 24.00.
