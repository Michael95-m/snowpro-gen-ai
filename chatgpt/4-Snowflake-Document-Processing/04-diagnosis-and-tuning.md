# 4.4 Diagnose errors and improve extraction

[Domain index](readme.md) · [Snowflake practice](practice/04-diagnosis-and-tuning.md)

## Diagnose the first failing step

| Symptom | Inspect | Likely action |
| --- | --- | --- |
| No directory row | Stage path, filename case, upload and last refresh | Verify with LIST and refresh the directory |
| Worksheet fails before returning rows | Query History error and query ID, active role and grants | Correct syntax or grant access to the stage, function and warehouse |
| One document returns a null or per-file error | Parser error details, file type, size and page selection | Correct that input and retry only its version |
| Query succeeds but extracts the subtotal | Source page, field question and validation | Specify “final total including shipping” and compare with labeled invoices |

`GET_PRESIGNED_URL` gives a temporary URL to inspect staged bytes when supported by stage encryption and access. Generating a URL alone does not verify that the file exists. Keep the URL private during its lifetime.

## Improve accuracy with a baseline

Start with a representative labeled set. Track exact invoice ID matches, amount mismatches, missing fields and cost per accepted invoice. Limit pages when the required fields are on known pages.

For recurring layout-specific errors, test better field descriptions first. If errors persist, **fine-tuning arctic-extract** uses labeled file, question and response data in a Snowflake Dataset. Start a training job, inspect its status and invoke the resulting model through `AI_EXTRACT`. Use held-out documents from different templates to compare it with the original extractor.

**What one training example contains** · A staged file path identifies the invoice. The prompt maps `total_due` to a question about the final total. The reviewed response maps that same key to `28.00`. Include examples where a field is absent, and split training and validation by document so the same invoice cannot appear on both sides.

**Snowflake documentation** · [Parser errors](https://docs.snowflake.com/en/user-guide/snowflake-cortex/parse-document) · [Presigned URLs](https://docs.snowflake.com/en/sql-reference/functions/get_presigned_url) · [Fine-tune arctic-extract](https://docs.snowflake.com/en/user-guide/snowflake-cortex/arctic-extract-finetuning)
