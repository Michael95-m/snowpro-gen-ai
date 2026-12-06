# 1.1 Choose a Snowflake AI service

[Domain index](readme.md) · [Snowflake practice](practice/01-choose-a-service.md)

A **large language model (LLM)** generates an answer a token at a time using patterns learned during training. **Inference** is what happens when you send the trained model a new input. In Snowflake, a SQL query can invoke inference for each row of a table.

A data engineer receives three requests about refunds. Each needs a different kind of evidence.

| Request | Start with | Evidence to check |
| --- | --- | --- |
| “Label these messages as billing or delivery.” | Cortex AI Functions in SQL | One label per input row, compared with a human label |
| “What does the refund policy say about opened items?” | Cortex Search, then an LLM to draft the answer | Retrieved passage, policy version and source ID |
| “How much did we refund last month?” | Cortex Analyst over a semantic view | Generated SQL, date filter and definition of refund amount |
| “How much did we refund, and which policy explains it?” | Cortex Agent with Analyst and Search tools | SQL result for the amount and a cited passage for the policy |

## Who operates the model?

- **Managed inference** means Snowflake runs the model. A function such as `AI_COMPLETE` sends an input to a supported model and returns its answer.
- **Fine-tuning** trains a supported base model on labeled examples to change its behavior. It suits a repeated output pattern. A policy that changes weekly belongs in a searchable source you can update.
- **Bring your own model** when you already have weights or custom inference code. The Model Registry records versions and signatures. Snowpark Container Services (SPCS) runs workloads that need a container or GPU. [Worked example](../2-Snowflake-Gen-AI-Functions/05-bring-your-own-model.md)

## Where the work happens

Use the AI Studio or Playground interface to try an input, SQL to apply it to rows, and a REST API to call the capability from an application. Snowflake Intelligence, now documented as **Snowflake CoWork**, gives business users a conversational interface to agents.

**Cortex Code** helps developers write and explain code in Snowsight or from the CLI. The current docs call it **CoCo**. The guide also names **Copilot inline**, whose inline experience now uses Cortex Code. Review generated SQL and its result before using it.

**Snowflake documentation** · [Cortex AI Functions](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql) · [Cortex Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) · [CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-intelligence) · [Copilot inline](https://docs.snowflake.com/en/user-guide/snowflake-copilot-inline) · [Fine-tuning](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-finetuning)
