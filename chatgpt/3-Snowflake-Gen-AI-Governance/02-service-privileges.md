# 3.2 Grant and revoke service access

[Domain index](readme.md) · [Snowflake practice](practice/02-service-privileges.md)

## Access depends on the feature and its objects

A **database role** such as `SNOWFLAKE.CORTEX_ANALYST_USER` grants a capability to an account role. An **application role** can authorize a managed model. An **object privilege** such as SELECT or USAGE authorizes an operation on a named resource.

| Consumer | Check the required access |
| --- | --- |
| AI Functions | Applicable function privilege plus `SNOWFLAKE.CORTEX_USER`, or `SNOWFLAKE.AI_FUNCTIONS_USER` for supported scalar functions. `CORTEX_EMBED_USER` is the specialized embedding role. Check the specific embedding function’s grants. |
| Cortex Analyst | `CORTEX_ANALYST_USER` or a broader qualifying role. Check the semantic view privileges and warehouse for query execution. For a staged semantic model, also check stage and referenced data access. |
| Cortex Search | USAGE on the service and its database/schema. The service returns indexed data using owner’s rights. Design an index containing only rows and fields its consumers may see. |
| Cortex Agents | `CORTEX_AGENT_USER` or a broader qualifying role, USAGE on the agent and its parents, plus privileges for the tools and warehouses it invokes. |
| Snowflake Intelligence / CoWork | Access to the experience and configured agents, plus the grants for those agents’ data and tools. Seeing an agent in the UI does not establish access to all of its tools. |

**Producer privileges differ.** A search creator needs the schema privilege to create a service, appropriate source access, a warehouse for indexing and embedding access. A person querying an existing service does not need to operate its indexing warehouse.

**Revocation** removes one path. If an account role inherits another grant through its hierarchy or PUBLIC, its effective access can survive the revoke. Inspect the privilege chain before concluding that the revoke failed.

**Snowflake documentation** · [Snowflake database roles](https://docs.snowflake.com/en/sql-reference/snowflake-db-roles) · [AI privileges](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql-privileges-and-access) · [Analyst](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst) · [Search](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-overview) · [Agent privileges](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) · [CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-intelligence)
