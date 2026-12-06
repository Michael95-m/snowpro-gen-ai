# 2.4 Add AI to a SQL pipeline

[Domain index](readme.md) · [Snowflake practice](practice/04-enrichment-pipelines.md)

## Where AI fits in a pipeline

| Step | Example | What to persist |
| --- | --- | --- |
| Extract | Read the order number from a message | Raw value and source ID |
| Enrich | Add a routing category to the ticket | Label, input version and configuration version |
| Augment | Generate a paraphrase to test a classifier | Mark it as synthetic and link the original example |
| Transform | Translate messages, then summarize per category | Original language, translation and grouping key |

Keep ordinary SQL for exact rules such as amounts, joins and deduplication. A model adds value where the source carries meaning in language, images or documents.

## Decide what counts as new

Suppose ticket 42 is reworded after the first run. An output keyed only by ID would silently reuse the old label. Track a source version or content hash, plus the version of the labels or prompt. Either change can require a new prediction.

**Before inference**, select pending keys and deduplicate the input. **After inference**, store the raw result, validate its shape and reconcile successful, failed and pending rows against the input count.

**Retry behavior** · Keep failed inputs visible. A rerun should skip successful unchanged rows, and retry failures with an explicit limit when a service is unavailable.

**Snowflake documentation** · [AI functions](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql) · [Data pipelines](https://docs.snowflake.com/en/user-guide/data-pipelines-intro) · [Classification](https://docs.snowflake.com/en/sql-reference/functions/ai_classify)
