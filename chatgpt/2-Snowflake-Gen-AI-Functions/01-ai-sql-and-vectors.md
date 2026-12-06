# 2.1 AI functions and vector operations

[Domain index](readme.md) · [Snowflake practice](practice/01-ai-sql-and-vectors.md)

## Pick the function by the shape of its output

| Desired output | Function | Example |
| --- | --- | --- |
| Free text or a typed object | `AI_COMPLETE` | Generate a reply, or specify the fields a downstream table needs |
| One or more labels / a Boolean | `AI_CLASSIFY` / `AI_FILTER` | Route a ticket / keep messages asking for refunds |
| Named fields / sentiment | `AI_EXTRACT` / `AI_SENTIMENT` | Pull an order ID / score the customer's tone |
| Translated or redacted text | `AI_TRANSLATE` / `AI_REDACT` | Localize a message / remove recognized personal details |
| One summary / a summary across rows | `SNOWFLAKE.CORTEX.SUMMARIZE` / `AI_SUMMARIZE_AGG` | Summarize one long note / a week of tickets |
| A custom answer across rows | `AI_AGG` | Identify recurring problems per product using `GROUP BY` |
| Document text / audio transcript | `AI_PARSE_DOCUMENT` / `AI_TRANSCRIBE` | Read a PDF / transcribe a staged recording |
| A vector / a similarity score | `AI_EMBED` / `AI_SIMILARITY` | Store reusable embeddings / compare two inputs directly |

**Structured output** constrains the fields and types. A valid object can still contain the wrong order ID. Use `AI_COMPLETE` with a response format and validate the value against source data.

~~~sql
SELECT AI_COMPLETE(model => 'llama3.3-70b',
  prompt => 'Extract the order code from: Please cancel order B-19.',
  response_format => TYPE OBJECT(order_code STRING)) AS extracted;
~~~

## Working with vectors

An embedding represents each item as a point. Compare inputs made with the **same model and dimensions**. Two unrelated models can produce arrays of the same length in different coordinate systems.

| Operation | Interpretation |
| --- | --- |
| `VECTOR_COSINE_SIMILARITY` / `VECTOR_INNER_PRODUCT` | Rank larger first. Cosine compares direction. The inner product also depends on magnitude unless normalized. |
| `VECTOR_L1_DISTANCE` / `VECTOR_L2_DISTANCE` | Rank smaller first. L1 adds absolute coordinate gaps. L2 measures straight-line distance. |
| `VECTOR_TRUNCATE` / `VECTOR_NORMALIZE` | Keep leading dimensions / rescale a nonzero vector to unit length. Test retrieval quality after truncation. |
| `VECTOR_SUM`, `VECTOR_MIN`, `VECTOR_MAX`, `VECTOR_AVG` | Combine vectors coordinate by coordinate across rows. A group average can represent a cluster center. |

## Helpers around inference

- `AI_COUNT_TOKENS` estimates input size for a particular function and, where applicable, model. `PROMPT` builds a template with values such as text and files. `TO_FILE` turns a staged path into a file input.
- `SPLIT_TEXT_RECURSIVE_CHARACTER` breaks long text at preferred boundaries. `SPLIT_TEXT_MARKDOWN_HEADER` uses Markdown headers to keep section context. Retain the source ID with every chunk.
- The guide includes `SNOWFLAKE.CORTEX.COMPLETE` with structured outputs and `TRY_COMPLETE`, its error-tolerant counterpart. A null from a failed call belongs in your retry or review flow.

**Snowflake documentation** · [AI functions](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql) · [Structured outputs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/complete-structured-outputs) · [Vector functions](https://docs.snowflake.com/en/sql-reference/functions-vector) · [Token helper](https://docs.snowflake.com/en/sql-reference/functions/ai_count_tokens) · [Embeddings](https://docs.snowflake.com/en/sql-reference/functions/ai_embed)
