# 4.3 Automate document processing

[Domain index](readme.md) · [Snowflake practice](practice/03-document-pipeline.md)

## What happens after an upload?

| Component | Responsibility |
| --- | --- |
| Stage directory table | Exposes file metadata when refreshed. A file can be present on the stage before a manual refresh makes it visible in the directory. |
| Stream | Records changes since its offset. Reading it with SELECT lets you inspect pending rows. A committed DML statement that consumes it advances the offset. |
| Task | Executes SQL with the task owner's privileges and configured compute. A condition such as `SYSTEM$STREAM_HAS_DATA` can skip work when the stream is empty. |
| Result table | Keeps file identity, parser settings, raw output and failure details. A validation step publishes accepted business fields. |

**A useful processing key** combines stage/path, file version and parser configuration. A new document at an old path or a changed prompt can justify reprocessing. Reading the same unchanged file twice should not double-count an invoice.

**Failure boundary** · A statement failure rolls back its DML and the stream offset. A successful statement that saves a per-file error consumes the change. Retry those rows from a stored failure list after fixing the cause.

**Snowflake documentation** · [Directory table pipeline](https://docs.snowflake.com/en/user-guide/data-load-dirtables-pipeline) · [Streams](https://docs.snowflake.com/en/user-guide/streams-intro) · [Execute a task](https://docs.snowflake.com/en/sql-reference/sql/execute-task) · [Parse output and error details](https://docs.snowflake.com/en/sql-reference/functions/ai_parse_document)
