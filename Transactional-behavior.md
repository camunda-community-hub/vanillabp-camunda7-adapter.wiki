# Transactional behavior

Camunda 7 runs **embedded** inside the application's JVM. Its engine commands join the caller's transaction
(Spring-managed on Spring Boot, JTA/Narayana on Quarkus), so the adapter reports
`needsTwoPhaseCommitForStartingWorkflows() == false`: there is no two-phase commit and no transaction outbox
involved, and engine queries are immediately consistent.

## Starting a workflow

`ProcessService#startWorkflow(aggregate)` creates the process instance inside your transaction:

- the workflow-aggregate ID becomes the Camunda **business key**,
- the workflow module ID becomes the **tenant ID**, unless the
  [name-clash-avoidance mode](Configuration#keeping-workflow-modules-apart) says otherwise,
- the instance is committed or rolled back **together with the workflow aggregate**.

Neither ghost workflows (started in the BPMS, aggregate rolled back) nor lost workflows (aggregate written, start
lost) are possible. This is the reason to run Camunda 7 embedded.

## Completing tasks and correlating messages

The same holds for `completeTask` / `cancelTask`, `completeUserTask` / `cancelUserTask` and `correlateMessage`:
they run within the caller's transaction. A rolled-back `completeTask` leaves the task open.

## Exception: adapter ids with their OWN datasource

An engine configured with [`data-source-name`](Configuration#several-engines-side-by-side) CANNOT join the
caller's transaction: its commands commit on an adapter-internal transaction manager bound to that datasource.
For such an adapter id the adapter reports `needsTwoPhaseCommitForStartingWorkflows() == true` and every operation
runs through VanillaBP's regular **two-phase** path:

- *phase one* (inside your transaction) does nothing against the engine, because a remote call here would
  reintroduce ghost process instances on rollback;
- *phase two* (after your commit, dispatched via the phase-two outbox) executes idempotently: a start is skipped
  if a running instance with the same business key and tenant exists; correlations carry
  waiting-subscription / already-started pre-checks tolerating stale entries.

Like every outbox-based operation this keeps an **at-least-once residual window**. The in-transaction guarantee
above applies ONLY to adapter ids sharing the application's datasource.

This is acceptable for the migration scenario such ids exist for, where the OLD engine mostly *continues*
existing instances rather than starting new ones. Note that an application using such an adapter id needs a
phase-two outbox (provided out of the box by the VanillaBP platform integration for JPA/JDBC and MongoDB setups).

## Job execution

Asynchronous continuations run on the engine's job executor (see
[Engine wiring](Configuration#engine-wiring)). A job runs in its own transaction: the `@WorkflowTask` handler's
business changes and the engine's state advance together, and a technical exception rolls both back so the job is
retried. A `TaskException` is no failure here: the aggregate changes commit with the engine's transaction, which
also carries the routing through the error boundary event.

Because the handler shares that transaction with the engine, a transaction annotation of your application in the
handler's call chain takes the engine's transaction down with it. The job then fails and is retried until its
retries are used up, and the incident recorded at the task reports a rolled-back transaction rather than the cause.
VanillaBP therefore refuses to boot with such an annotation on a `@WorkflowTask` method and fails the task with a
guiding message when the annotation sits on a bean the handler calls; see
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#your-own-transaction-annotation-breaks-this-contract)
in the VanillaBP wiki.
