# 012: A Condition that is sometimes wrong inside Apply to each

📎 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:share:7540980013668503552/

![Two iterations sharing one variable](diagram.png)

## The symptom
Inside an **Apply to each**, a flow sets a variable (here: the status code of **Update file properties**) and a
**Condition** checks it right after. The same input gives different results: a locked file returns 400, but
"StatusCode is not equal to 200" sometimes comes out **false**. No error is shown.

## Why
Variables belong to the whole flow run, not to one iteration. With concurrency on, iterations run at the same time:
1. Iteration A sets `StatusCode` to 400.
2. Iteration B sets `StatusCode` to 200.
3. Iteration A's Condition reads 200 → false (should be true).

## Fix
**Apply to each → Settings → Concurrency control → Degree of parallelism: 1** (or switch concurrency control off).
Iterations then run one after another, so each Condition reads the value its own iteration set. Slower with many
items, but correct.

Check this on any loop that uses **Set variable**, even if you don't remember turning concurrency on. In my flow it
was already set to 20.
