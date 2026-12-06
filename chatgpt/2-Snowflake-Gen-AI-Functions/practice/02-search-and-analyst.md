# Lab 2.2 · Test Cortex Search and Cortex Analyst

[Study note](../02-search-and-analyst.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Part A · A metric you can verify.** Use the dedicated schema in setup. These objects persist for Snowsight. Your role needs CREATE TABLE and CREATE SEMANTIC VIEW.

~~~sql
CREATE TABLE lab_orders AS
SELECT column1::INT AS order_id, column2::VARCHAR AS region,
       column3::NUMBER(10,2) AS net_amount
FROM VALUES (1,'East',12),(2,'East',8),(3,'West',7);

CREATE SEMANTIC VIEW lab_sales
  TABLES (o AS lab_orders PRIMARY KEY (order_id))
  DIMENSIONS (o.sales_region AS region)
  METRICS (o.net_sales AS SUM(o.net_amount))
  COMMENT = 'One row per order. Net sales in USD.';

SELECT region, SUM(net_amount) AS net_sales
FROM lab_orders GROUP BY region ORDER BY region;
~~~

In the Cortex Analyst playground, select `LAB_SALES` and ask “What are net sales by sales region?” Inspect the generated SQL and run it. Check East = 20 and West = 7. Save the question and reviewed SQL as a verified query if you own the semantic view.

**Part B · Find a passage.** This optional part creates a billed Search service. Use the dedicated schema, replace `LAB_WH` with your warehouse, and drop the service at the end of this sitting. Creation needs CREATE CORTEX SEARCH SERVICE, warehouse USAGE, source SELECT and the required embedding access.

~~~sql
CREATE TABLE lab_policy AS
SELECT column1::VARCHAR AS id, column2::VARCHAR AS body
FROM VALUES ('R1','Opened books may be returned within 14 days.'),
            ('S1','Standard delivery takes three business days.');

CREATE CORTEX SEARCH SERVICE lab_policy_search
  ON body ATTRIBUTES id WAREHOUSE = LAB_WH TARGET_LAG = '1 day'
  AS SELECT id, body FROM lab_policy;

CREATE TEMP TABLE lab_retrieval_hit AS
SELECT SNOWFLAKE.CORTEX.SEARCH_PREVIEW(
  'GENAI_STUDY_DB.LAB.LAB_POLICY_SEARCH',
  '{"query":"Can I send back an opened book?","columns":["ID","BODY"],"limit":1}'
) AS hit;
~~~

Inspect the saved hit and use it as the only evidence for a generated answer.

~~~sql
SELECT hit:results[0] AS passage FROM lab_retrieval_hit;

SELECT AI_COMPLETE('llama3.3-70b',
  CONCAT('Answer using only the quoted policy. Cite its ID. If silent say unknown. ',
         'Can I return an opened book? ID: ', GET_IGNORE_CASE(hit:results[0],'id')::STRING,
         ' Passage: ', GET_IGNORE_CASE(hit:results[0],'body')::STRING)) AS grounded_answer
FROM lab_retrieval_hit;
~~~

Look for `R1` and its 14-day rule in both the retrieved passage and the answer. If the index is initializing, inspect the service in Snowsight before retrying. Compare retrieval with the SQL total from Part A. Each result has a different source.

**Optional agent exercise** · While both objects exist, create a practice agent in Snowsight if your role has CREATE AGENT. Add an Analyst tool pointing to `LAB_SALES` and a Search tool pointing to `LAB_POLICY_SEARCH`. Describe each tool’s source and set the warehouse for Analyst.

Ask “What were net sales in East, and how many days do I have to return an opened book?” Inspect the tool calls. The expected evidence is USD 20 from the sales table and 14 days from R1. If only one tool ran, inspect the descriptions, instructions and grants. Delete the practice agent before removing its tools.

**Cleanup**

~~~sql
DROP CORTEX SEARCH SERVICE IF EXISTS lab_policy_search;
DROP TABLE IF EXISTS lab_policy;
DROP SEMANTIC VIEW IF EXISTS lab_sales;
DROP TABLE IF EXISTS lab_orders;
~~~
