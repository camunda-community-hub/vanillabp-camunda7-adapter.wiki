# Deviations

Where this adapter does not deliver what VanillaBP's platform-wide contract promises. Each entry names the gap and,
where there is one, what will close it. The full explanation lives in the adapter's
[`README.md`](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md), which is
linked per entry.

Everything not listed here works as the [VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)
describes it. An engine on its own datasource is not a deviation but a documented mode, see
[Configuration](Configuration#choosing-the-datasource).

## External tasks are not supported

A service task wired by `camunda:topic` is not served: this adapter delivers tasks through the engine's own
execution, not through the external-task API. No timeline yet.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#task-processing-execution-model)

## `table-prefix` does not start an engine

An adapter id configured with `table-prefix` fails the boot: `database-schema-update` does not create the
prefixed tables, and the engine's first query against them aborts the start. Until this is resolved, keep several
adapter ids apart by their datasource. Story 47 clarifies what Camunda supports here and then delivers either the
schema creation or a guiding startup check plus honest documentation.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#table-prefix)

## A task wired by *Expression* is rejected only at runtime

A task whose `@WorkflowTask` method declares `@TaskId` has to be wired by *Delegate expression*, and the adapter
notices a task wired by *Expression* when that task executes, as an incident on a running workflow, although the
wiring is known at deployment time. The message names the task, the process, the module and the remedy. Story 50
moves the check into the deployment.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#asynchronous-task-wiring-is-checked-at-runtime)

## New jobs wait for the next acquisition cycle

A transaction creating an asynchronous continuation does not wake the job executor up, so the job waits for the
executor's regular acquisition instead of starting right after the commit, which version 1 achieved with its
`WakeupJobExecutor`. Planned as a follow-up, no date yet.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#new-jobs-wait-for-the-next-acquisition-cycle)

## No element history at history level `none`

An engine configured with history level `none` records no activities, so `getWorkflowHistory` reports the
definition the workflow runs on and a `null` element history, the SPI's documented "not supported by the
underlying BPMS". This follows your engine's history configuration and is resolved by raising it.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#viewing-workflows-story-26)

## Quarkus: JVM mode only

The Quarkus extension does not support native images. The engine stack (MyBatis, JUEL, scripting, reflective
delegate instantiation) is reflection-heavy, Camunda never supported native images and neither do the forks, so
this will not change.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#quarkus-jvm-mode-only)

## Quarkus: no Cockpit, Tasklist and Admin

Camunda's web applications are a servlet application built on Spring, so
[they run on Spring Boot only](Cockpit-Tasklist-and-Admin). Nothing equivalent is planned for Quarkus.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#camundas-web-applications)
