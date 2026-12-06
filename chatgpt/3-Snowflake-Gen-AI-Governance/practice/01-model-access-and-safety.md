# Lab 3.1 · Inspect model controls and redact text

[Study note](../01-model-access-and-safety.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Inspect first** · In Snowsight, use a limited study role. These statements inspect settings without changing access for other users.

~~~sql
SELECT CURRENT_ROLE(), CURRENT_SECONDARY_ROLES(), CURRENT_REGION();
SHOW APPLICATION ROLES LIKE 'CORTEX-MODEL%' IN APPLICATION SNOWFLAKE;
SHOW PARAMETERS LIKE 'CORTEX_MODELS_ALLOWLIST' IN ACCOUNT;
SHOW PARAMETERS LIKE 'CORTEX_ENABLED_CROSS_REGION' IN ACCOUNT;
~~~

Record one role name and the routing setting. A role in the list is a role that exists. To establish that your account role inherited it, inspect grants in [lab 3.2](02-service-privileges.md). An empty legacy-parameter result can reflect availability or visibility.

**Test one data control** · Run a redaction on an invented address.

~~~sql
SELECT AI_REDACT('For the duplicate charge, contact lee@example.com.') AS cleaned;
~~~

Check that the original email is absent and the billing issue is still understandable. Run again with “Use account code XY-42 for the duplicate charge.” A custom internal identifier can survive general-purpose redaction. For that case, remove the identifier deterministically before passing text to the model.
