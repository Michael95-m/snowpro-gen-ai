# Lab 2.1 · Classify tickets and rank vectors

[Study note](../01-ai-sql-and-vectors.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

In your setup worksheet, classify two messages whose labels you know. One call is made per row.

~~~sql
WITH examples(id, body, expected) AS (
  SELECT * FROM VALUES (1,'I was billed twice.','billing'),
                       (2,'My parcel never arrived.','delivery')
), scored AS (
  SELECT id, expected, AI_CLASSIFY(body, ['billing','delivery']) AS result
  FROM examples
)
SELECT id, expected, result:labels[0]::STRING AS actual,
       actual = expected AS matched
FROM scored ORDER BY id;
~~~

**Check** · Read the actual labels before looking at the Boolean. A null deserves investigation. Two correct labels confirm these two cases only.

Now rank two hand-written vectors. This step uses SQL math and makes no model calls.

~~~sql
WITH candidates AS (
  SELECT 'A' AS id, [2,0]::VECTOR(FLOAT,2) AS v UNION ALL
  SELECT 'B', [0,1]::VECTOR(FLOAT,2)
)
SELECT id, VECTOR_COSINE_SIMILARITY(v,[1,0]::VECTOR(FLOAT,2)) AS cosine,
       VECTOR_L2_DISTANCE(v,[1,0]::VECTOR(FLOAT,2)) AS distance
FROM candidates ORDER BY cosine DESC;
~~~

A points in the query’s direction, so cosine is approximately 1. B is perpendicular, so cosine is approximately 0. Replace A with `[20,0]`. Its cosine stays about 1 while its L2 distance rises to 19.

**Try real embeddings** · Use a supported embedding model and compare “late shipment” with “parcel delay.” Repeat with “duplicate charge” and record which pair scores higher.

~~~sql
SELECT VECTOR_COSINE_SIMILARITY(
  AI_EMBED('snowflake-arctic-embed-l-v2.0','late shipment'),
  AI_EMBED('snowflake-arctic-embed-l-v2.0','parcel delay')
) AS similarity;
~~~
