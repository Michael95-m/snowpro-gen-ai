# Lab 2.4 · Enrich new tickets once

[Study note](../04-enrichment-pipelines.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

Use a single worksheet session. The two temporary tables disappear at the end of the session. This small exercise assumes one writer and one row per ticket version.

~~~sql
CREATE TEMP TABLE ticket_input (id INT, revision INT, body STRING);
INSERT INTO ticket_input VALUES
  (1,1,'I was charged twice.'),(2,1,'My parcel is late.');
CREATE TEMP TABLE ticket_labels
  (id INT, revision INT, config STRING, prediction VARIANT);
~~~

Insert only versions that lack a successful result. Execute this block twice.

~~~sql
INSERT INTO ticket_labels
SELECT i.id, i.revision, 'labels-v1',
       AI_CLASSIFY(i.body,['billing','delivery'])
FROM ticket_input i
WHERE NOT EXISTS (
  SELECT 1 FROM ticket_labels o
  WHERE o.id=i.id AND o.revision=i.revision AND o.config='labels-v1'
    AND o.prediction:labels[0] IS NOT NULL
);

SELECT id, revision, prediction:labels[0]::STRING AS label
FROM ticket_labels ORDER BY id, revision;
~~~

**Check** · With both calls successful, the first insert adds two rows and the second adds zero. If a call fails, inspect its record and limit retries. This teaching table keeps failed attempts as history.

**Change one input** · Insert the row below, repeat the inference block, and confirm only one new prediction was needed. The earlier result is still available.

~~~sql
INSERT INTO ticket_input VALUES (2,2,'The parcel arrived but the charge is wrong.');
~~~

For multiple writers, serialize processing of a batch or design an atomic claim and publish step. A standard table’s declared primary key alone cannot prevent competing inserts.
