# 3.4 Trace and evaluate an AI application

[Domain index](readme.md) · [Snowflake practice](practice/04-observability.md)

## Trace the path to a wrong answer

A **trace** follows one request from question to answer. A **span** records one operation, such as retrieval, reranking or generation. Logs can describe an error inside a span. A run evaluates an application version across a dataset.

Imagine the answer says “30 days” for an opened book. If retrieval returned the sealed-book policy, improve retrieval first. If retrieval returned the correct 14-day passage, examine the generation prompt and answer.

| Metric | Question it answers | How it can fail alone |
| --- | --- | --- |
| Context relevance | Did the retrieved passages help answer the question? | A useful passage can still be ignored. |
| Groundedness | Does the evidence support what the answer claims? | A well-supported answer can address the wrong question. |
| Answer relevance | Does the answer address the user’s request? | A direct answer can still invent the deadline. |
| Exact match / human review | Is the known number, label or citation correct? | Equivalent wording may need normalization or human judgment. |

## Instrument, run, compare

Use the **TruLens SDK** with a Snowflake connection to instrument the application entry point and retrieval/generation steps. Label what each span represents and attach question, context and response to the appropriate spans. Record model and prompt versions.

Snowflake AI Observability stores trace events in `SNOWFLAKE.LOCAL.AI_OBSERVABILITY_EVENTS`. In Snowsight’s Evaluations area, compare two runs on the same dataset. Inspect individual traces alongside averages, latency and cost. Restrict access to payloads that may contain user text.

**Snowflake documentation** · [AI Observability](https://docs.snowflake.com/en/user-guide/snowflake-cortex/ai-observability) · [Metrics, events and privileges](https://docs.snowflake.com/en/user-guide/snowflake-cortex/ai-observability/reference) · [Evaluate an application](https://docs.snowflake.com/en/user-guide/snowflake-cortex/ai-observability/evaluate-applications-trulens)
