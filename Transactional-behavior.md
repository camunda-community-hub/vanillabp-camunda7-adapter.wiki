Camunda 7 runs inside your application's JVM and on your application's database. It would therefore be possible to
let the engine do everything inside your transaction, and this adapter did that until it ran into the one thing
that model cannot offer: **an operation which loses a concurrency conflict cannot be repeated.**

1. [What happens when you call VanillaBP](#what-happens-when-you-call-vanillabp)<br>
   Which operations run after your commit, and which ones still answer inside it.
1. [Why it is worth the change](#why-it-is-worth-the-change)<br>
   The concurrency conflict which cannot be repeated inside the caller's transaction.
1. [What this means for you](#what-this-means-for-you)<br>
   What your code has to expect from an operation which happens after the commit.
1. [What did NOT change](#what-did-not-change)<br>
   The parts of the old behaviour which are still exactly as they were.
1. [What an engine on its own datasource changes here](#what-an-engine-on-its-own-datasource-changes-here)<br>
   The second transaction that mode introduces, and what follows from it.

## What happens when you call VanillaBP

An operation which progresses a workflow (starting it, completing or cancelling a task, correlating a message,
broadcasting a signal, pushing the changed aggregate) is executed **after your transaction committed**, through
VanillaBP's [phase-two outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).
Your call writes the outbox entry in the same transaction as your business data, and the entry is dispatched right
after the commit. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#2-a-workflow-is-progressed-after-the-callers-commit)

What your call still does immediately is **ask**: an embedded engine answers from your own transaction, exactly and
for free. So these still fail where you made the call, not in a log file later:

| You call | What is checked before your transaction may commit |
|---|---|
| `completeTask` / `cancelTask` | the task (the parked execution) still exists |
| `completeUserTask` / `cancelUserTask` | the user task still exists |
| `correlateMessage` | an execution of this workflow waits for that message, and with a correlation id: that it expects exactly this one |
| `startWorkflowByMessage` | the process of your `ProcessService` has a message start event of that name |
| `startWorkflow` | nothing, there is no state yet to check |

## Why it is worth the change

An application answering an open task while a timer job of the same workflow runs used to meet this:

```
OptimisticLocking ENGINE-03005 Execution of 'UPDATE ExecutionEntity[63]' failed.
Entity was updated by another transaction concurrently.
```

Camunda's own job executor survives such a collision by re-running the whole command in a transaction of its own.
VanillaBP could not do that inside your transaction: every engine command joins it, so a failing command leaves it
rollback-only, and repeating only the engine part in a transaction of its own would advance the process while your
data rolls back, a ghost progress. Through the outbox the operation is simply **repeated** until it succeeds.

## What this means for you

- **An outbox is required.** Configure one (JDBC/gruelbox on Spring Boot, JDBC or MongoDB on Quarkus); the
  application says so while booting if none can be resolved.
- **"The engine has done it when my method returns" no longer holds.** It has been *scheduled* when your method
  returns and happens right after the commit. Code which read engine state immediately after such a call has to
  wait for the workflow instead, which is what it had to do on every other BPMS all along.
- **`@Transactional` keeps its meaning.** Your aggregate and the outbox entry commit together, and the workflow
  progresses only if that commit happened.
- **Repeating is at-least-once.** Every operation is idempotent: a start skips an existing instance with the same
  business key and tenant, completing or cancelling checks that the task is still there, correlating checks the
  subscription. A failure the engine rejects as a wrong request (`BadUserRequestException`) is not repeated at all:
  the outbox entry is blocked immediately and the log says why.
- **A repeated start looks only at workflows started since you called `startWorkflow`.** Before VanillaBP repeats
  a start, it asks the engine's history whether the workflow exists already. It counts only the workflows of the
  aggregate which started at or after the moment the start was planned. So where the first workflow of an aggregate
  ended and you [start a second one](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#a-second-workflow-on-the-same-aggregate),
  a failed first attempt is repeated, and the ended workflow does not count as the new one.

## What did NOT change

While the engine shares your datasource it still **delivers** tasks inside its own transaction: your
`@WorkflowTask` method, the aggregate it changes and the engine's state commit or roll back together, and a job the
engine retries proves that nothing was committed. That is why nothing is deduplicated there, see
[Configuration](Configuration). [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#6-a-task-handler-runs-inside-the-engines-own-job-transaction---the-delivery-record-part-superseded-by-decision-39)

VanillaBP still writes a record of such a delivery, and that record answers no repetition. It says which BPMS holds
the task and which kind of id its id is, which is what a later call about that task reads: see
[what a record of a delivery is for](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again).
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#39-a-delivery-is-recorded-in-both-datasource-modes-and-only-the-deduplication-differs)

## What an engine on its own datasource changes here

An engine configured with a [`data-source-name`](Configuration#choosing-the-datasource) of its own cannot join your
transaction, so the sentence above stops holding for the inbound direction. Your handler runs in a transaction
VanillaBP opens on your datasource, and that one commits before the engine's job does. A crash in between leaves
the aggregate changed and the job unfinished, so the engine hands the same job out again - the at-least-once
delivery every remote BPMS has:

```mermaid
sequenceDiagram
  autonumber
  participant E as Engine (its own datasource)
  participant V as VanillaBP
  participant H as Your @WorkflowTask method
  participant DB as Your datasource
  E->>V: execute job 42
  V->>DB: BEGIN
  V->>H: invoke(aggregate)
  V->>DB: save aggregate + record delivery 'job 42'
  V->>DB: COMMIT
  E--xE: the job transaction fails
  E->>V: execute job 42 again
  V->>DB: read the record of 'job 42'
  V-->>E: the recorded outcome, your method is not entered again
```

Step 4 of the picture is what makes the difference. The adapter reports the id of the job as the identity of the
delivery, the engine keeps that id while it decrements the job's retries, and the core writes the processed
delivery down under it, in the very transaction which saves your aggregate. The repeated delivery finds that
record, reports the outcome it holds, and your method stays untouched. Where no delivery log is available your
application says so once while booting and names both ways out, a `TaskDeliveryLog` bean of your own or the switch
turning deduplication off.

### A user-task notification still runs again

A user task gets no job for itself: one transaction creates every user task the token reaches, so the job would
name several notifications and the second would read as a repetition of the first. What is unique per task is
generated while the task is created and does not survive the rollback which produces the repetition. So a handler
notified about a created or cancelled user task carries the repetition itself, in both datasource modes.

A record of that delivery is written all the same. It deduplicates nothing, and it tells a later caller that the id
belongs to a user task: `completeTask` called with the id of a user task is answered with the method it should have
called, instead of a list of guesses. The record lives as long as `vanillabp.delivery.retention` allows, counted
from the moment your handler ran, because no redelivery arrives to move it on. A user task open longer than that
loses its record, and a wrong call about it gets the list of guesses again.

### What happens outside your transaction stays yours

A mail or a payment happens while the handler runs and before any record exists, so a second delivery of a handler
which crashed halfway sends it again. Key such decisions on the state of the workflow
aggregate. This is the price of the mode, and the reason the shared datasource is the default.
