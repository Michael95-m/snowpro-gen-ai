# 1.2 Prompts, context and retrieval

[Domain index](readme.md) · [Snowflake practice](practice/02-prompts-and-context.md)

## What goes into a prompt?

Give the model a task, the evidence it can use, and an output rule. For example, “Use policy R1. Return the deadline and policy ID. If the policy is silent, say unknown.” A **token** is a unit of model input or output. The **context window** is the model’s capacity for the request, including room for the answer.

A long chat history competes with retrieved passages for that space. Keep the last question, the relevant evidence and enough history to resolve phrases like “what about opened books?”

**Zero-shot** prompting gives the instruction alone. **Few-shot** prompting adds examples, such as “charged twice → billing” and “parcel late → delivery.” Examples help when your labels have a specific business meaning. They also consume input tokens on every call.

A lower **temperature** usually makes output less varied. It cannot guarantee a correct deadline. Check the cited passage even when repeated answers sound consistent.

## How the model gets evidence

- **Embeddings** encode meaning as vectors. Search can combine meaning with exact words, so both “money back” and an exact policy number can lead to useful passages. A multi-index service can search different fields, such as title and body, with field-specific queries.
- **Retrieval-augmented generation (RAG)** retrieves passages at question time and puts them in the prompt. Keep the document ID with each passage. A **Cortex Knowledge Extension** gives consumers access to a provider’s searchable content through Snowflake Marketplace.
- **Semantic views** define business quantities and relationships for Analyst. YAML can describe logical tables, dimensions, metrics, synonyms and verified questions with SQL. Autopilot can propose a starting view from data and query history. Check the grain and totals yourself.
- **Agents** can choose among tools. The Model Context Protocol (MCP) gives clients a common way to discover and invoke exposed tools. The caller still needs permission for the operation.

## What a semantic definition looks like

This fragment belongs inside a logical table in a semantic-view YAML file. Here every row represents one order. If the source grain changes to one row per item with the order total repeated, the same definition will overcount.

~~~yaml
metrics:
  - name: net_sales
    description: Total net sales in USD across orders
    expr: SUM(net_amount)
~~~

For a test dataset with two orders worth USD 12 and USD 8, a verified question is “What are total net sales?” The reviewed SQL should return 20. A synonym such as “net revenue” changes how a user can ask the question while leaving the arithmetic unchanged.

## Calling a service

**SQL** suits a table transformation. **REST** suits an application that sends questions and handles structured responses. For Search, grant consumers access to the service deliberately because its index is built from data visible to the owner.

**Cross-region inference** lets Snowflake process a request in a permitted region when the model needs it. The account parameter `CORTEX_ENABLED_CROSS_REGION` controls routing. Consider which geography may process the prompt, model availability and network latency.

**CLI example** · In an installed and configured CoCo CLI, `cortex` opens a session and `cortex --resume <session_id>` resumes one. In Snowsight, select SQL and ask the coding assistant to explain its filters.

**Snowflake documentation** · [Search](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-overview) · [Semantic Views Autopilot](https://docs.snowflake.com/en/user-guide/views-semantic/autopilot) · [Semantic YAML](https://docs.snowflake.com/en/user-guide/views-semantic/semantic-view-yaml-spec) · [MCP](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp) · [Knowledge Extensions](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-knowledge-extensions/cke-overview) · [CLI commands](https://docs.snowflake.com/en/user-guide/cortex-code/cli-reference) · [Regional inference](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cross-region-inference)
