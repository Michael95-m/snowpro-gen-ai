# Lab 1.2 · Ground an answer in a policy

[Study note](../02-prompts-and-context.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Goal** · See what evidence changes in one answer. Use the setup worksheet, an allowed text model and synthetic text. This is a manually supplied passage so you can isolate generation before building a Search service.

~~~sql
SET lab_model = 'llama3.3-70b';
SET policy = 'R1: Opened books may be returned within 14 days of delivery.';
SELECT AI_COMPLETE($lab_model,
  CONCAT('Answer only from the passage. Include its ID. If absent say unknown. ',
         'Question: How long do I have to return an opened book? Passage: ', $policy)
) AS answer;
~~~

1. Verify the response against two exact facts, `14 days` and `R1`. A confident tone earns no credit.
2. Replace the question with “Who pays return shipping?” Run it again. The passage gives no shipping rule, so the expected answer is “unknown.”
3. If the answer invents a rule, save the question, the passage and the output as a failed case. In a real pipeline this case belongs in the evaluation set.

**Inspect routing** · Run the following read-only statement and record the value used by your account. If the example model is unavailable, choose an allowed text model from the current availability list.

~~~sql
SHOW PARAMETERS LIKE 'CORTEX_ENABLED_CROSS_REGION' IN ACCOUNT;
~~~
