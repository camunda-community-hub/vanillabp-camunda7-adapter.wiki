Camunda 7 can suspend a process instance, in Cockpit or through the engine's API. While it is suspended, the engine
refuses every answer to one of its tasks. This page says what your application sees then and what it has to do.

The short version: a call of `completeTask`, `cancelTask`, `completeUserTask` or `cancelUserTask` on a task of a
suspended instance throws `io.vanillabp.spi.process.WorkflowSuspendedException`. Your transaction rolls back and the
task stays open. Catch the exception where your user can be told, and make the same call again once somebody
activated the instance. An answer which was already on its way after your commit waits until the activation and then
goes through. You do not have to do anything for it.

1. [What your call sees](#what-your-call-sees)<br>
   The exception, the calls which throw it and what to do with it.
1. [An answer which was already on its way](#an-answer-which-was-already-on-its-way)<br>
   The outbox entry waits, uses no attempt, and goes through after the activation.
1. [What counts as suspended](#what-counts-as-suspended)<br>
   A called process instance and a suspended process definition.
1. [What an extension hears](#what-an-extension-hears)<br>
   Extensions of VanillaBP learn about the refusal, and your call does not change.
1. [Coming from version 1](#coming-from-version-1)<br>
   The engine's exception you may have caught, and the new case after your commit.

## What your call sees

| You call | On a task of a suspended instance |
|---|---|
| `completeTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `cancelTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `completeUserTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `cancelUserTask` | throws `WorkflowSuspendedException`, your transaction rolls back |

The exception is part of the VanillaBP SPI, not of the engine. Every adapter of a BPMS which can suspend a workflow
throws the same type, so code which catches it keeps working after a move to another BPMS.

The check costs nothing extra. Your call already asks the engine whether the task exists, see
[Transactional behavior](Transactional-behavior#what-happens-when-you-call-vanillabp). The same query says whether
the task is suspended.

## An answer which was already on its way

VanillaBP answers a task in two steps: the check above runs inside your transaction, and the command to the engine
runs after your commit, through the
[phase-two outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).
If somebody suspends the instance between the two, the engine would refuse the command.

So the adapter asks again before it sends the command. If the instance is suspended, the outbox entry waits. It asks
again every 30 seconds, for as long as the instance is suspended, and none of these attempts counts against its
retries. Once the instance is activated, the next attempt goes through. So the answer is at most 30 seconds late
after the activation.

The wait has no time limit. `vanillabp.outbox.wait-for-visibility-at-most` does not block such an entry, even over a
weekend. If the instance is deleted while it is suspended, the wait ends as well: the next attempt finds the task
gone.

Somebody can still suspend the instance in the moment between that question and the command. The engine then throws
its `SuspendedEntityInteractionException`, and the adapter treats it the same way: the entry waits.

## What counts as suspended

The engine decides, and the adapter adds no rule of its own:

- A process instance started by a call activity has an id of its own. It is not suspended with its caller, and its
  tasks can be answered as usual.
- A process definition suspended without `includeProcessInstances(true)` stops new starts and leaves its running
  instances alone. Their tasks can be answered.

## What an extension hears

Each time the adapter finds a suspended instance, it tells the extensions of VanillaBP. It does so just before
your call gets the exception, and just before the outbox entry waits, on every attempt. The extension gets the
adapter id, the workflow module, the process, the aggregate id, the process instance id and the task.

Your application sees nothing of this. Whatever an extension does with the news, your call gets the same
exception. The Business Cockpit for Camunda 7 does not need it, because the history of the engine reports every
suspension anyway. See [Extensions](https://github.com/vanillabp/adapter-platform-integration/wiki/Extensions) for
what an extension author gets.

## Coming from version 1

Version 1 completed a task inside your transaction. On a suspended instance the engine threw its own
`SuspendedEntityInteractionException` at your call. Version 2 throws `WorkflowSuspendedException` instead. If you
caught the engine's exception, catch the one of the SPI now. Your transaction still rolls back, as before.

The wait in the outbox is new. Version 1 had no step after your commit, so it had no such case.
