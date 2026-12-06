# Lab 1.1 · Route three business questions

[Study note](../01-choose-a-service.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

Use the [setup worksheet](../../setup.md). This exercise needs a warehouse and one classification call. The three inputs are deliberately small enough to check by hand.

1. Calculate a refund total in SQL. Each row represents one payment event.

~~~sql
SELECT SUM(amount) AS refunded_usd
FROM VALUES ('refund', 12), ('sale', 40), ('refund', 8)
     AS payments(kind, amount)
WHERE kind = 'refund';
~~~

2. Classify a message with a managed function.

~~~sql
SELECT AI_CLASSIFY('I was billed twice.', ['billing','delivery']) AS prediction;
~~~

3. Find a policy by its known ID. This tiny lookup gives you a baseline for the Search lab.

~~~sql
SELECT body FROM VALUES
  ('R1','Opened books may be returned within 14 days.'),
  ('S1','Express shipping takes two days.')
  AS policies(id, body)
WHERE id = 'R1';
~~~

**Check** · The total is 20. Inspect the returned labels for `billing` and the policy text for `14 days`. A generated number without the payment query would give you no way to reconcile the total.

**Try it** · Change the message to “My parcel is late.” Compare the new label. The payment total and policy come from different sources and stay the same.
