# Workflow tasks on Camunda 7

The generic contract of a `@WorkflowTask` method (aggregate loaded, method invoked, aggregate saved; `TaskException`
= BPMN error with committed changes; any other exception = rollback and retry) is described in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks). This page adds
what Camunda 7 does with it.

## Wiring in the BPMN

Implement a service task (also send, business-rule and script tasks) as **Expression** `${myTaskDefinition}` or as
**Delegate expression**. The expression text names the `@WorkflowTask` method's task definition, which defaults
to the method name:

| Method | BPMN implementation | Expression |
|---|---|---|
| `@WorkflowTask void processPayment(Ride ride)` | Expression | `${processPayment}` |
| `@WorkflowTask(taskDefinition = "chargeCustomer")` | Expression | `${chargeCustomer}` |
| a method declaring `@TaskId` | **Delegate expression** | `${myAsyncTask}` |

At deployment the adapter validates both directions (every BPMN task has a matching method, every method matches a
task of one of its class' BPMN processes) with guiding messages.

**External tasks (`camunda:topic`) are not supported yet.**

## Transaction boundaries and retries

The adapter forces `asyncBefore`/`asyncAfter` onto service-like tasks at parse time: **every task runs in its own
job transaction**, which aligns the embedded engine with remote BPMS (several tasks in one transaction is an
anti-pattern). The handler runs INSIDE that job transaction, with the CDI request context activated on Quarkus, so
business changes and engine state commit or roll back together.

A technical exception therefore rolls back the job transaction. The engine's job executor retries the job (3
attempts by default) and finally creates an incident. Since the engine is embedded and transactional, handlers are
**not** invoked at-least-once the way remote BPMS invoke them, but idempotent handlers remain good practice.

## Asynchronous tasks (`@TaskId`)

A method declaring a `@TaskId` parameter leaves the task open. The value is the parked execution's ID.

- Such a task **must be wired by *Delegate expression***. A task wired by *Expression* completes when the
  expression returns and could never stay open, which a guiding error explains at runtime.
- `ProcessService#completeTask(aggregate, taskId)` signals the parked execution, and
  `#cancelTask(aggregate, taskId, errorCode)` signals it with the adapter's cancel marker so the behavior
  propagates the BPMN error (error-boundary routing).
- Both run **entirely within the caller's transaction** on engines sharing the application's datasource: a
  rollback leaves the task open, business data and engine state stay consistent automatically. Adapter ids on
  their own datasource run two-phase through the outbox instead, see
  [Transactional behavior](Transactional-behavior).
- `@TaskEvent CANCELED` **is** delivered: an END execution listener attached at parse time invokes handlers
  subscribing to lifecycle events when the open task's activity is canceled (interrupting boundary event, instance
  termination), within the cancellation's transaction.

## User tasks

The user task's **`camunda:formKey` is the task definition**. A matching `@WorkflowTask` method is an OPTIONAL
notification handler:

- It is invoked on the engine's global CREATE and DELETE task-listener events, delivering `@TaskEvent` `CREATED` /
  `CANCELED` and the task's ID via `@TaskId`. The listeners are attached as BUILT-IN listeners at parse time, so
  they run before modeller-defined ones.
- The handler never completes the task. `ProcessService#completeUserTask` maps to `TaskService.complete`,
  `#cancelUserTask` to `TaskService.handleBpmnError` (error-boundary routing), within the caller's transaction on
  shared-datasource engines and two-phase on separate-datasource adapter ids.

## Expressions read the workflow aggregate

Gateway conditions, timer definitions and multi-instance collections like `${riskAcceptable}` or `${items}`
resolve against the workflow aggregate identified by the business key (getter → boolean getter → field). Spring
beans remain resolvable on Spring Boot. No process variables need to be set, because the aggregate is the source
of truth.

## Task-scoped configuration

The adapter currently has no task-scoped configuration keys, so the
[four-level configuration pattern](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#task-scoped-adapter-configuration)
therefore does not apply to Camunda 7. Retry behavior is the engine's (job executor retries), configured on the
engine respectively in the BPMN (`camunda:failedJobRetryTimeCycle`).

## Versions of a process

Camunda 7 counts a process definition's version upwards per BPMN process id, and a running instance stays on the
version it was started with. The adapter reports that version with every task, every user-task event, every start
the engine performs on its own and every end of a workflow, so
[`@WorkflowTask(version = ...)`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#versions-of-a-process)
and its siblings work here without any prerequisite.

The version of a running execution is resolved ONCE per process definition id and then answered from memory: the
engine delivers tasks inside its own transaction, so a repository query per task execution would be paid by every
workflow.

A boundary may also name the model's `camunda:versionTag`. Placing a tag in the deployment order needs the engine's
definition query, which the adapter runs once per process while the application starts (right after the deployment,
so a tag deployed by this very start is included) and again only for a version it has never seen - a version another
node deployed during a rolling deployment. What the deployment itself reported costs no query at all: the deploy
command names the version the engine assigned to every model, tag included.

## Sharing workflow-aggregate data

This adapter runs the engine **embedded**: BPMN expressions are evaluated against the workflow aggregate ITSELF (the adapter's EL resolver reads it live). Nothing has to be handed over for the model to work, so the default of this adapter is: **nothing is shared**.

What you DO share, by annotating the aggregate, an attribute or a getter with `@SyncWithBPMS` (see [workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)), is written as **Camunda process variables for one purpose only: context information for operators** looking at a workflow in Cockpit. VanillaBP never reads those variables back, and the aggregate stays the single source of truth.

The variables are written when the workflow is started and refreshed when an asynchronous task is completed or canceled. They are NOT refreshed after every `@WorkflowTask` method, again on purpose: an expression never depends on them (the engine reads the aggregate live), so refreshing them on the hot path would cost without buying anything. The operator context therefore shows the state of the last of the moments named above. For the current state, look at the aggregate.

**The one place variables ARE read** is `@TaskParam`: a parameter your `@WorkflowTask` method asks for is taken from the task's input mapping, which is the BPMN model handing something over on purpose, not a sync.

Because expressions read the aggregate live, a gateway may use any attribute — also one which is not shared.

