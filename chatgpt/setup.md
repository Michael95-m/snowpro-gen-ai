# Set up a Snowflake practice worksheet

[Study index](readme.md)

## Before the first lab

Use a personal sandbox and a small auto-suspending warehouse. Most SQL examples process one or two rows. Some advanced labs use additional resources and identify those steps locally. Snowflake bills AI services separately from warehouse compute.

1. In a Snowsight SQL workspace, select your sandbox role and an X-Small warehouse you can use. In the examples, `LAB_WH` is a placeholder for that warehouse. A task or Search service needs its warehouse name in its definition.
2. Use a fresh, dedicated database and schema. The following creates them once if you have the privileges. If your administrator provides a sandbox instead, replace `GENAI_STUDY_DB.LAB` everywhere, including quoted service names, Python registration and task conditions.

~~~sql
CREATE DATABASE GENAI_STUDY_DB;
CREATE SCHEMA GENAI_STUDY_DB.LAB;
~~~

3. Run this context block in each new worksheet session. Keep the same session for labs using temporary tables. Check the active role and warehouse before creating objects.

~~~sql
USE DATABASE GENAI_STUDY_DB;
USE SCHEMA LAB;
SELECT CURRENT_ROLE(), CURRENT_WAREHOUSE(), CURRENT_DATABASE(),
       CURRENT_SCHEMA(), CURRENT_REGION();
~~~

**AI access** · Your role needs applicable AI function and database-role grants. Examples that name a model also need an available, permitted model for that feature. If `llama3.3-70b` is unavailable, substitute an allowed text model that supports the operation. [Privileges](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql-privileges-and-access) · [Models and regions](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql)

## At the end of a session

- Follow the lab cleanup beside the code that creates a Search service, task or app. A suspended warehouse alone does not stop Search serving costs. End notebook sessions and remove any separately created compute pools after container practice.
- Temporary tables disappear with the SQL session. Keep the study database for the next lab. Once you have finished the entire set, inspect its contents before removing it.
- If `GENAI_STUDY_DB` was created solely for these exercises, `DROP DATABASE GENAI_STUDY_DB;` removes the database and its objects. Account roles and compute resources live outside that database and need their own cleanup.
