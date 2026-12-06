# 3.1 Model access and data safety

[Domain index](readme.md) · [Snowflake practice](practice/01-model-access-and-safety.md)

## Follow a request through three controls

1. **Can the role call the function?** Current AI Functions access uses an applicable Snowflake database role and the account-level `USE AI FUNCTIONS` privilege or a per-function grant. A role can have permission to read a table while lacking permission to call AI on its rows.
2. **Can it use this model?** Model application roles grant access to specific managed models. The exam also names `CORTEX_MODELS_ALLOWLIST`. Where the legacy allowlist still applies, either it or RBAC can permit access. Snowflake is retiring the parameter and recommends model RBAC.
3. **Where may inference run?** Region support and `CORTEX_ENABLED_CROSS_REGION` determine eligible processing locations. Storage staying in the account region and a prompt being processed elsewhere are compatible facts.

**Scenario** · Removing one model role fails to block a model. Inspect inherited grants, secondary roles, all-model roles and any legacy allowlist. Test with a limited user. An administrator role can bypass the model restriction you are trying to test.

## Data handling and answer quality

| Risk | Control | Check |
| --- | --- | --- |
| Contact details in a prompt or log | Select only necessary fields, redact sensitive text and restrict logs | Inspect redaction on representative examples, including missed identifiers |
| Unsafe generated content | Enable applicable Cortex Guard or guardrails for the endpoint | Evaluate blocked and allowed examples alongside normal traffic |
| Invented claim | Retrieve current evidence, require a source and allow “unknown” | Trace each claim to a passage |
| Uneven quality across groups | Evaluate meaningful cohorts with representative labeled examples | Compare error rates, including small cohorts and false refusals |

## Authenticating a REST client

Use a mechanism supported by the chosen endpoint, such as an OAuth access token, key-pair JWT or programmatic access token (PAT). Keep credentials in a secret store. The token identifies a principal, and role grants determine what that principal can do.

An HTTP 401 suggests checking the token, account and expiry first. For a 403, inspect the selected role, endpoint requirements and object grants.

**Snowflake documentation** · [Model access control](https://docs.snowflake.com/en/user-guide/snowflake-cortex/governance-and-availability/model-access-control) · [Function privileges](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql-privileges-and-access) · [Regional inference](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cross-region-inference) · [Redaction](https://docs.snowflake.com/en/sql-reference/functions/ai_redact) · [REST authentication](https://docs.snowflake.com/en/developer-guide/snowflake-rest-api/authentication)
