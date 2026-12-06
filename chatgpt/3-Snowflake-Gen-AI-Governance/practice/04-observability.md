# Lab 3.4 · Compare two retrieval runs

[Study note](../04-observability.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Compare two saved retrieval outputs** · This SQL exercise uses labeled fixtures so you can calculate the result yourself. It does not require an evaluation service or generate trace events.

~~~sql
WITH cases(run, question_id, expected_source, retrieved_source) AS (
  SELECT * FROM VALUES
    ('v1',1,'R1','S1'),('v1',2,'S1','S1'),('v1',3,'R2','R2'),
    ('v2',1,'R1','R1'),('v2',2,'S1','S1'),('v2',3,'R2','R2')
)
SELECT run, COUNT(*) AS total,
       COUNT_IF(expected_source=retrieved_source) AS top_one_hits,
       ROUND(top_one_hits / total,2) AS hit_rate
FROM cases GROUP BY run ORDER BY run;
~~~

**Check** · v1 retrieves the expected source in 2 of 3 cases and v2 in 3 of 3. If v2 still gives the wrong deadline, a retrieval metric alone will miss it. Add expected and actual deadline columns and score them separately.

**Inspect a real trace** · If you have a recorded application, open AI & ML → Evaluations, choose its version and run, then open one failed record. Inspect the retrieval span’s returned passage and the generation span’s response. Record the first step where the evidence diverges.

For a first recorded app, use the [Snowflake TruLens walkthrough](https://docs.snowflake.com/en/user-guide/snowflake-cortex/ai-observability/evaluate-applications-trulens) with a lab schema. Instrument a retrieval step, run the same two policy questions for two versions, and compare their traces. Requires the observability privileges in the linked reference and may incur evaluation charges.
