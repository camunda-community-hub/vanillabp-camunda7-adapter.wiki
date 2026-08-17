# Transactional behavior

Camunda 7 runs inside your application's JVM and on your application's database. It would therefore be possible to
let the engine do everything inside your transaction, and this adapter did that until it ran into the one thing
that model cannot offer: **an operation which loses a concurrency conflict cannot be repeated.**

## What happens when you call VanillaBP

An operation which progresses a workflow (starting it, completing or cancelling a task, correlating a message,
broadcasting a signal, pushing the changed aggregate) is executed **after your transaction committed**, through
VanillaBP's [phase-two outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).
Your call writes the outbox entry in the same transaction as your business data, and the entry is dispatched right
after the commit.

What your call still does immediately is **ask**: an embedded engine answers from your own transaction, exactly and
for free. So these still fail where you made the call, not in a log file later:

| You call | What is checked before your transaction may commit |
|---|---|
| `completeTask` / `cancelTask` | the task (the parked execution) still exists |
| `completeUserTask` / `cancelUserTask` | the user task still exists |
| `correlateMessage` | an execution of this workflow waits for that message, and with a correlation id: that it expects exactly this one |
| `startWorkflowByMessage` | a message start event of that name is deployed |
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

## What did NOT change

The engine still **delivers** tasks inside its own transaction: your `@WorkflowTask` method, the aggregate it
changes and the engine's state commit or roll back together, and a job the engine retries proves that nothing was
committed. That is why this adapter deduplicates no deliveries, see [Configuration](Configuration).
