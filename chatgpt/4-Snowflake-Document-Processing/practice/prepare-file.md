# Stage the sample invoice

[Domain labs](readme.md) · [Shared worksheet setup](../../setup.md)

1. Open [the two-page invoice](files/invoice-1042.pdf). Page 1 shows invoice INV-1042 for USD 28.00. Page 2 gives different deadlines for opened and sealed books.
2. In the dedicated lab schema, create an internal stage with a directory table. Use the role that owns the stage or has the necessary read/write privileges.

~~~sql
CREATE STAGE IF NOT EXISTS lab_docs
  ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE')
  DIRECTORY = (ENABLE = TRUE);
~~~

3. In Snowsight, open the stage and upload `invoice-1042.pdf` to its root, keeping the original filename and PDF format. Refresh the directory and verify one matching path.

~~~sql
ALTER STAGE lab_docs REFRESH;
SELECT relative_path, size FROM DIRECTORY(@lab_docs)
WHERE relative_path='invoice-1042.pdf';
~~~

Labs 4.1, 4.2 and 4.4 share this stage. Lab 4.3 uses a fresh stage to observe a new arrival. After the shared labs, run `DROP STAGE GENAI_STUDY_DB.LAB.LAB_DOCS;` to remove the practice copy.
