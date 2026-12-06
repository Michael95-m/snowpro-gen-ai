# Lab 3.2 · Trace a role’s effective access

[Study note](../02-service-privileges.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Read-only route** · Use your setup worksheet. Copy the role name returned by the first statement into the session variable automatically.

~~~sql
SET study_role = (SELECT CURRENT_ROLE());
SHOW GRANTS TO ROLE IDENTIFIER($study_role);
SHOW GRANTS TO ROLE PUBLIC;
~~~

Pick one direct privilege and one inherited role from the output if visible. Write down the granting object, grantee and permitted operation. For an agent that can answer policy questions but fails on revenue, investigate its Analyst tool and warehouse grants separately from Search.

**Hands-on grant/revoke** · In a personal sandbox with permission to create roles and grant on your practice table, run the following. Use a fresh role name. Nothing is granted to a user or to PUBLIC.

~~~sql
CREATE TABLE lab_grant_probe (id INT);
CREATE ROLE genai_lab_reader_probe;
GRANT SELECT ON TABLE lab_grant_probe TO ROLE genai_lab_reader_probe;
SHOW GRANTS TO ROLE genai_lab_reader_probe;
REVOKE SELECT ON TABLE lab_grant_probe FROM ROLE genai_lab_reader_probe;
SHOW GRANTS TO ROLE genai_lab_reader_probe;
DROP ROLE genai_lab_reader_probe;
DROP TABLE lab_grant_probe;
~~~

**Check** · SELECT appears on the first inspection and disappears on the second. To let a user actually query the table you would also grant usage on the parent database, schema and warehouse, then assign the account role. The exercise isolates one object grant.
