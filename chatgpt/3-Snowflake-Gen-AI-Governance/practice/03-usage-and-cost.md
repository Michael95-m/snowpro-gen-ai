# Lab 3.3 · Trace a tagged request to usage

[Study note](../03-usage-and-cost.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Use a tagged request** · The estimate and the real call use identical text and categories. Use a small warehouse and execute once.

~~~sql
ALTER SESSION SET QUERY_TAG = 'ges_c02_lab_33';
SELECT AI_COUNT_TOKENS('ai_classify','My parcel is late.',
                       ['billing','delivery']) AS estimated_input;
SELECT AI_CLASSIFY('My parcel is late.',['billing','delivery']) AS prediction;
SELECT LAST_QUERY_ID() AS classification_query_id;
ALTER SESSION UNSET QUERY_TAG;
~~~

Use a role with access to the Account Usage view. Look for the recorded query ID. If it has not arrived, save the ID and check later, without rerunning inference.

~~~sql
SELECT query_id, function_name, model_name, SUM(credits) AS function_credits
FROM snowflake.account_usage.cortex_ai_functions_usage_history
WHERE start_time >= DATEADD(day,-1,CURRENT_TIMESTAMP())
  AND query_tag = 'ges_c02_lab_33'
GROUP BY query_id, function_name, model_name
ORDER BY function_credits DESC;
~~~

**Check** · Read `METRICS` on the matching detail row for its unit. Function credits exclude warehouse credits. If you cannot read account-wide history, use your Snowsight Query History to confirm the tag and successful query ID. Record billing as unavailable.

**Account-level comparison** · This daily query includes other users and workloads. Its total can exceed yours.

~~~sql
SELECT usage_date, SUM(credits_used) AS ai_service_credits
FROM snowflake.account_usage.metering_daily_history
WHERE service_type='AI_SERVICES' AND usage_date >= DATEADD(day,-7,CURRENT_DATE())
GROUP BY usage_date ORDER BY usage_date;
~~~
