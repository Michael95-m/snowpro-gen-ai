# Lab 4.3 · Process a new document with a stream and task

[Study note](../03-document-pipeline.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Run a one-shot pipeline.** Use a new stage in the dedicated schema. Your task-owning role needs CREATE STAGE, TABLE, STREAM and TASK, warehouse USAGE, EXECUTE TASK on the account and applicable AI access. Replace `LAB_WH` below with the actual warehouse name.

~~~sql
CREATE STAGE lab_inbox ENCRYPTION=(TYPE='SNOWFLAKE_SSE') DIRECTORY=(ENABLE=TRUE);
CREATE STREAM lab_file_changes ON STAGE lab_inbox;
CREATE TABLE lab_parsed_files (path STRING, checksum STRING, outcome VARIANT);
~~~

Upload [invoice-1042.pdf](files/invoice-1042.pdf) to `LAB_INBOX` now, after creating the stream. Refresh the directory, then inspect the pending event.

~~~sql
ALTER STAGE lab_inbox REFRESH;
SELECT relative_path, md5, METADATA$ACTION FROM lab_file_changes;
~~~

Create a task with no recurring schedule. The merge stores the parser result or row-level error for each new file version. This lab has one fixed configuration and one writer.

~~~sql
CREATE TASK lab_parse_once WAREHOUSE=LAB_WH
  WHEN SYSTEM$STREAM_HAS_DATA('GENAI_STUDY_DB.LAB.LAB_FILE_CHANGES')
AS MERGE INTO lab_parsed_files t
USING (
  SELECT relative_path, md5 FROM lab_file_changes
  WHERE METADATA$ACTION='INSERT' AND relative_path='invoice-1042.pdf'
) s
ON t.path=s.relative_path AND t.checksum IS NOT DISTINCT FROM s.md5
WHEN NOT MATCHED THEN INSERT (path,checksum,outcome)
VALUES (s.relative_path,s.md5,
        AI_PARSE_DOCUMENT(TO_FILE('@lab_inbox',s.relative_path),{'mode':'LAYOUT'},TRUE));

EXECUTE TASK lab_parse_once;
~~~

Execution is asynchronous. Wait for the run to finish in Task History. Inspect any error there before rerunning.

~~~sql
SELECT path, outcome:error::STRING AS error, outcome:value:content::STRING AS body
FROM lab_parsed_files;
SELECT COUNT(*) AS pending_changes FROM lab_file_changes;
~~~

**Check** · Expect one stored file, a null error, readable invoice text, and zero pending changes. A captured per-file error still leaves a result row. Manually executing again with no new files should add zero rows.

**Cleanup after completion**

~~~sql
DROP TASK lab_parse_once;
DROP STREAM lab_file_changes;
DROP STAGE lab_inbox;
DROP TABLE lab_parsed_files;
~~~
