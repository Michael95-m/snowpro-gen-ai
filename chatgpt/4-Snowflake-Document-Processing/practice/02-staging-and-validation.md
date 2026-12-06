# Lab 4.2 · Inventory a file and check typed fields

[Study note](../02-staging-and-validation.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

Use [the staged invoice](prepare-file.md). First identify the exact file version in the directory.

~~~sql
SELECT relative_path, size, md5, last_modified
FROM DIRECTORY(@lab_docs) WHERE relative_path='invoice-1042.pdf';
~~~

Persist one extraction in a temporary table, then issue ordinary SQL checks on the saved response. Re-reading the table avoids repeated inference.

~~~sql
CREATE TEMP TABLE invoice_result AS
SELECT relative_path, md5, AI_EXTRACT(
  file => TO_FILE('@lab_docs',relative_path),
  responseFormat => {
    'invoice_id':'Extract the invoice ID, preserving its hyphen.',
    'currency':'Return the three-letter currency code.',
    'total_due':'Return the total including shipping, digits and decimal point only.'
  }) AS raw
FROM DIRECTORY(@lab_docs)
WHERE relative_path='invoice-1042.pdf';

SELECT relative_path, raw:response:invoice_id::STRING AS invoice_id,
       raw:response:currency::STRING AS currency,
       TRY_TO_DECIMAL(raw:response:total_due::STRING,12,2) AS total_due,
       IFF(invoice_id='INV-1042' AND currency='USD' AND total_due=24+4,
           'accept','review') AS decision
FROM invoice_result;
~~~

**Check** · One file should yield one invoice row. If it says `review`, inspect `raw` for the missing field or unexpected formatting. A null or incorrect value is a result to diagnose.

**Try a bad amount** · Run `SELECT TRY_TO_DECIMAL('USD ??',12,2);`. It returns NULL. Sending that row to review preserves the difference between an unknown amount and a real zero.
