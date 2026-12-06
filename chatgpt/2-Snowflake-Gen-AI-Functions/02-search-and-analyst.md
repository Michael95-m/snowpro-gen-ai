# 2.2 Search documents and analyze tables

[Domain index](readme.md) · [Snowflake practice](practice/02-search-and-analyst.md)

## When the answer lives in a document

1. **Prepare** the source. Parse a handbook to Markdown, split at sections, and store the document ID, page, version and chunk text. Small chunks isolate facts. Excessively small chunks can separate an exception from the rule.
2. **Retrieve** candidates. Cortex Search combines lexical matching and semantic retrieval. Keywords help with exact SKUs. Embeddings help when a customer uses different wording. A reranker can reorder candidates before generation.
3. **Generate and verify.** Send the strongest evidence to the LLM. Check whether it retrieved the right policy and whether the answer follows it. These are two separate failure points.

For audio, transcribe the recording before indexing the transcript. For an image, choose an image-capable model and supply the staged file. Preserve the recording time or image ID so the reviewer can inspect the original.

## When the answer lives in rows

Cortex Analyst translates a business question to SQL using semantic definitions. A **dimension** groups records, a **fact** represents a row-level measure, and a **metric** defines an aggregation. For revenue, decide whether refunded payments reduce the metric before exposing it.

| Analyst feature | When it helps |
| --- | --- |
| Verified Query Repository (VQR) | Pair a representative question with reviewed SQL. Check the result against a known total before verifying it. |
| Custom instructions | Define business rules for interpreting a term or generating SQL, such as the date column to use for sales. |
| Suggested questions | Offer a clear next question when the input admits multiple interpretations. |
| Cortex Search integration | Resolve a phrase to a real dimension value, such as a misspelled customer name, before filtering the table. |

## Selecting a model

Evaluate candidates on the same examples. Record correct answers, latency, cost and supported inputs. A larger model may help with complex instructions but adds latency or cost. A missing policy passage calls for better retrieval. A consistently wrong output style may benefit from examples or fine-tuning.

**Provisioned Throughput** reserves inference capacity for a supported workload. It is a capacity decision for predictable demand. First measure peak requests, tokens and latency with representative prompts.

**Snowflake documentation** · [Cortex Search](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-overview) · [Semantic views](https://docs.snowflake.com/en/sql-reference/sql/create-semantic-view) · [Analyst](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst) · [Verified queries](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst/verified-query-repository) · [Search for dimension values](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst/cortex-analyst-search-integration) · [Provisioned Throughput](https://docs.snowflake.com/en/user-guide/snowflake-cortex/provisioned-throughput)
