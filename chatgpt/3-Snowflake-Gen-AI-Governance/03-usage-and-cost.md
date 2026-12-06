# 3.3 Measure and control AI spend

[Domain index](readme.md) · [Snowflake practice](practice/03-usage-and-cost.md)

## Match the bill to the workload

| Workload | Main drivers | What to change first |
| --- | --- | --- |
| AI Functions | Function, model, input/output tokens or pages processed, plus warehouse time | Reduce repeated calls, irrelevant context and unnecessary pages. Cap generated output. |
| Agents and Analyst | Model/tool activity, conversation length, Analyst usage and SQL execution | Keep the relevant history, narrow tools, optimize generated SQL and inspect retries. |
| Cortex Search | Warehouse refresh, embedding/index work, indexed volume and serving | Index needed columns and rows, choose a suitable refresh lag, remove an unused service. |
| SPCS | Compute pool node family, active nodes, running time and storage | Size to demand, stop unused services, suspend idle pools and inspect pool metering. |

**Worked estimate** · At 100 messages with 150 input and 20 output tokens each, budget for roughly 15,000 input and 2,000 output tokens, plus any function overhead. Multiply each by the applicable model rate. `AI_COUNT_TOKENS` estimates input. Usage history tells you what was billed.

## Choose the usage view

All names below refer to `SNOWFLAKE.ACCOUNT_USAGE`. Check each view’s time grain, units and reporting delay before reconciling totals.

| Question | History to inspect |
| --- | --- |
| Which AI function or SQL query drove spend? | `CORTEX_AI_FUNCTIONS_USAGE_HISTORY`. The exam guide also names `CORTEX_AISQL_USAGE_HISTORY`, the older token-oriented view. |
| Which surface generated the usage? | `CORTEX_ANALYST_USAGE_HISTORY`, `CORTEX_AGENT_USAGE_HISTORY` or `CORTEX_REST_API_USAGE_HISTORY` |
| What did Search or reserved capacity cost? | `CORTEX_SEARCH_DAILY_USAGE_HISTORY` and `CORTEX_PROVISIONED_THROUGHPUT_USAGE_HISTORY` |
| What was metered for the service by hour or day? | `METERING_HISTORY` or `METERING_DAILY_HISTORY` grouped by service type |

A tagged **query** identifies a worksheet or job. An **object tag** can identify the owning team of a supported resource. Use a quota where you need supported enforcement. Budgets provide monitoring and configured actions. Warehouse resource monitors alone do not cap serverless Cortex spend.

Avoid adding overlapping totals. For example, a service’s Search totals can already include embedding usage visible elsewhere.

**Snowflake documentation** · [AI function history](https://docs.snowflake.com/en/sql-reference/account-usage/cortex_ai_functions_usage_history) · [Guide-era AISQL view](https://docs.snowflake.com/en/sql-reference/account-usage/cortex_aisql_usage_history) · [Daily metering](https://docs.snowflake.com/en/sql-reference/account-usage/metering_daily_history) · [Search costs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-costs)
