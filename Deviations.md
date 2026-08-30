Where this adapter does not deliver what VanillaBP's platform-wide contract promises. Each entry names the gap and,
where there is one, what will close it. The full explanation lives in the adapter's
[`README.md`](https://github.com/vanillabp/camunda7-adapter/blob/main/README.md), which is
linked per entry.

Everything not listed here works as the [VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)
describes it. An engine on its own datasource is not a deviation but a documented mode, see
[Configuration](Configuration#choosing-the-datasource).

1. [External tasks are not supported](#external-tasks-are-not-supported)<br>
   A service task wired by `camunda:topic` is not served.
1. [New jobs wait for the next acquisition cycle](#new-jobs-wait-for-the-next-acquisition-cycle)<br>
   An asynchronous continuation starts with the executor's next round rather than right after your commit.
1. [No element history at history level `none`](#no-element-history-at-history-level-none)<br>
   What a viewer gets from an engine which records no activities.
1. [A `@WorkflowTask` method matching no task is not reported](#a-workflowtask-method-matching-no-task-is-not-reported)<br>
   Which half of the wiring validation this engine cannot answer.
1. [An overdue open task is only reported](#an-overdue-open-task-is-only-reported)<br>
   What `async-task-max-age-action` can and cannot do here.
1. [Quarkus: JVM mode only](#quarkus-jvm-mode-only)<br>
   Why there is no native image for this adapter, and that this will not change.
1. [Quarkus: no Cockpit, Tasklist and Admin](#quarkus-no-cockpit-tasklist-and-admin)<br>
   The web applications are served on Spring Boot only.

## External tasks are not supported

A service task wired by `camunda:topic` is not served: this adapter delivers tasks through the engine's own
execution, not through the external-task API. No timeline yet.
[Details](https://github.com/vanillabp/camunda7-adapter/blob/main/README.md#task-processing-execution-model)

## New jobs wait for the next acquisition cycle

A transaction creating an asynchronous continuation does not wake the job executor up, so the job waits for the
executor's regular acquisition instead of starting right after the commit, which version 1 achieved with its
`WakeupJobExecutor`. Planned as a follow-up, no date yet.
[Details](https://github.com/vanillabp/camunda7-adapter/blob/main/README.md#new-jobs-wait-for-the-next-acquisition-cycle)

## No element history at history level `none`

An engine configured with history level `none` records no activities, so `getWorkflowHistory` reports the
definition the workflow runs on and a `null` element history, the SPI's documented "not supported by the
underlying BPMS". This follows your engine's history configuration and is resolved by raising it.
[Details](https://github.com/vanillabp/camunda7-adapter/blob/main/README.md#viewing-workflows)

## A `@WorkflowTask` method matching no task is not reported

VanillaBP validates the wiring in both directions while an application starts: every BPMN task needs a method, and
every method needs a task of one of its BPMN processes
([wiring validation](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#wiring-validation-at-startup)).
On this adapter the second direction does not run, so a misspelled `taskDefinition` and a method left behind after a
model change stay quiet until a workflow reaches the task, where they become an incident. The first direction runs
here as everywhere, so a BPMN task without a method still ends the boot. A follow-up moves the check into the core,
where every adapter gets it.

## An overdue open task is only reported

VanillaBP measures how long a task left open by a `@TaskId` handler has been waiting and says so once it passed
`vanillabp.delivery.max-task-age`, see
[an open task and how old it is](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#an-open-task-and-how-old-it-is).
This engine holds such a task as a waiting execution rather than as a lock somebody renews, so there is nothing for
the adapter to stop doing and no incident to raise instead: the report is all that happens here.

## Quarkus: JVM mode only

The Quarkus extension does not support native images. The engine stack (MyBatis, JUEL, scripting, reflective
delegate instantiation) is reflection-heavy, Camunda never supported native images and neither do the forks, so
this will not change.
[Details](https://github.com/vanillabp/camunda7-adapter/blob/main/README.md#quarkus-jvm-mode-only)

## Quarkus: no Cockpit, Tasklist and Admin

Camunda's web applications are a servlet application built on Spring, so
[they run on Spring Boot only](Cockpit-Tasklist-and-Admin). Nothing equivalent is planned for Quarkus.
[Details](https://github.com/vanillabp/camunda7-adapter/blob/main/README.md#camundas-web-applications)
