Where this adapter does not deliver what VanillaBP's platform-wide contract promises. Each entry names the gap and,
where there is one, what will close it. The full explanation lives in the adapter's
[`README.md`](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md), which is
linked per entry.

Everything not listed here works as the [VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)
describes it. An engine on its own datasource is not a deviation but a documented mode, see
[Configuration](Configuration#choosing-the-datasource).

1. [External tasks are not supported](#external-tasks-are-not-supported)
1. [A job due later waits for the next acquisition cycle](#a-job-due-later-waits-for-the-next-acquisition-cycle)
1. [A timer without a zone counts in the JVM's zone](#a-timer-without-a-zone-counts-in-the-jvms-zone)
1. [An error nobody catches ends the workflow as completed](#an-error-nobody-catches-ends-the-workflow-as-completed)
1. [An escalation nobody catches is simply dropped](#an-escalation-nobody-catches-is-simply-dropped)
1. [A transaction subprocess is the engine's alone](#a-transaction-subprocess-is-the-engines-alone)
1. [No element history at history level `none`](#no-element-history-at-history-level-none)
1. [A `@WorkflowTask` method matching no task is not reported](#a-workflowtask-method-matching-no-task-is-not-reported)
1. [An overdue open task is only reported](#an-overdue-open-task-is-only-reported)
1. [Compensation handlers are undone in no guaranteed order](#compensation-handlers-are-undone-in-no-guaranteed-order)
1. [A compensation runs in one transaction](#a-compensation-runs-in-one-transaction)
1. [A standard loop is refused while deploying](#a-standard-loop-is-refused-while-deploying)
1. [Quarkus: JVM mode only](#quarkus-jvm-mode-only)
1. [Quarkus: no Cockpit, Tasklist and Admin](#quarkus-no-cockpit-tasklist-and-admin)

## External tasks are not supported

A service task wired by `camunda:topic` is not served: this adapter delivers tasks through the engine's own
execution, not through the external-task API. Asynchronous work does not need it: a `@TaskId` method leaves the
task open and `ProcessService#completeTask` completes it later, wired by `camunda:delegateExpression`. For an
engine which is only reachable over its REST API, a separate adapter `camunda7-external` is planned. Deploying such a task is refused with a guiding
message, unless your configuration says that a worker of your own polls the topic: `implemented-externally: true`
for the task, named by its element id or its topic
([a task something else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves)).
Meeting one in a version the engine ALREADY holds is a warning naming the version, because that model
is only being read and nobody can change it any more.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#external-tasks)

## A job due later waits for the next acquisition cycle

A job which is due NOW starts right after the commit which wrote it, because the engine hints its own executor for
those. A job due LATER, a timer or the retry of a failed job, waits for the next acquisition cycle: 5 seconds,
widening to 60 while nothing happens. Set `sleep-until-something-is-due` for the adapter id and the executor waits
for the due date instead, which also stops the polling of an idle application; the key is off by default, because
replacing the timing of an engine is not done to an application which did not ask. The operator has to add one
database index for it, and VanillaBP's own outbox keeps polling either way.
[Details](Configuration#letting-an-idle-engine-go-quiet)

## A timer without a zone counts in the JVM's zone

A workflow module is meant to behave the same on every BPMS, and a timer is one place where it does not. Nothing
in this adapter sets a time zone or a clock on the engine, so the engine reads a timer value the way a Java
program reads a date: a value naming no zone is read in the zone the JVM runs in.

Measured on 2026-09-26 against the pinned engine 7.24.0, through the engine's own `DueDateBusinessCalendar`. The
`timeDate` value `2026-12-24T09:00:00` becomes 03:30 UTC in a JVM on `Asia/Kolkata` and 09:00 UTC in one on
`Europe/Dublin`. The same value written as `2026-12-24T09:00:00+02:00` becomes 07:00 UTC in both, so an offset or
a zone in the value settles the question.

A duration counts in wall-clock time here rather than in absolute hours. Measured the same day: with the engine
clock on 2026-10-24 at 12:00 in `Europe/Berlin`, a `timeDuration` of `P1D` comes due on 2026-10-25 at 12:00 local
time, which is 25 hours later because the autumn change falls in between. That is convenient for a business
deadline, and it is the JVM's zone which decides it, so a container moved to another zone moves the deadline with
it.

Two ways to make a timer say the same thing everywhere: write the zone or the offset into the value, or work the
point in time out in your application and share it as an `Instant`, see
[which time zone a timer counts in](https://github.com/vanillabp/adapter-platform-integration/wiki/Timers#which-time-zone-a-timer-counts-in).

## An error nobody catches ends the workflow as completed

BPMN leaves this case open on purpose: what a process does when no activity in the hierarchy catches a thrown
error is the engine's to decide. VanillaBP hands the error over and never looks back, so what your operators
see is whatever the engine does. On Camunda 7 they see a workflow which looks finished.

Measured on 2026-09-26 against the pinned engine 7.24.0, with a service task throwing a BPMN error whose code
no boundary event catches:

- the call which started the workflow returns normally, and so does the task when the job executor runs it,
- no incident is created, and nothing is logged at WARN or above,
- the workflow ends at that task. The end event behind it is never reached, and the history records the
  instance as completed,
- the end execution listener of the process fires, which is where this adapter reports the end of a workflow
  from. It carries no delete reason, so a `@WorkflowEnded` method hears the kind `COMPLETED`, and the end event
  it is told about is the id of the activity which threw rather than an end event.

So an error code nobody catches reads like a workflow which ran to its end, and the only place it can be found
is the model. Give every code you throw a boundary event, or catch the ones you do not expect at the outermost
activity and let the model decide what happens then, see
[where that error goes](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#where-that-error-goes).
A cluster does not have to answer the same way: Camunda 8 leaves an incident for this case.

## An escalation nobody catches is simply dropped

BPMN says an escalation is not critical: whatever threw it carries on. What it does not say is what becomes of
an escalation which finds no catch event. This engine drops it without a word.

Measured on 2026-09-26 against the pinned engine 7.24.0. A process throws an escalation whose code nothing in
the model catches. The token walks on from the throw event to the end event, the instance completes, no
incident is created and nothing is logged at WARN or above. The workflow looks exactly like one where nobody
ever escalated.

Nothing of VanillaBP notices either. An escalation code is prefixed at deployment like a message or a signal
name and that is all this adapter does with it, and there is no way to raise an escalation from application
code, see
[an escalation your code cannot raise](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#an-escalation-your-code-cannot-raise).
So a mistyped escalation code is found by reading the model and in no other way.

## A transaction subprocess is the engine's alone

BPMN's cancel event may be modelled inside a transaction subprocess and nowhere else. VanillaBP has no notion
of either. Nothing in this adapter asks what kind of container an element sits in. Its deployment checks read the
processes, the service-like tasks, the user tasks and the start events, and the parse listener hooks the same
kinds while the engine reads a model.
A transaction subprocess is not among them, so nothing is added to it and nothing is refused, and a task drawn
inside one is wired exactly like a task outside it.

The engine does run the construct. Measured on 2026-09-26 against the pinned engine 7.24.0: a transaction
subprocess holding a cancel end event, with a cancel boundary event attached to it, deploys and executes. The
cancel end event fires, the flow leaves the subprocess through the boundary event and the workflow carries on
behind it. So the construct works here, and it works without VanillaBP knowing about it.

The word cancel means something else everywhere else in these wikis, `cancelTask` and
`WorkflowEnd.Kind.CANCELED` above all, see
[this cancel is not BPMN's cancel event](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#this-cancel-is-not-bpmns-cancel-event).

## No element history at history level `none`

An engine configured with history level `none` records no activities, so `getWorkflowHistory` reports the
definition the workflow runs on and a `null` element history, the SPI's documented "not supported by the
underlying BPMS". This follows your engine's history configuration and is resolved by raising it.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#viewing-workflows)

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

## Compensation handlers are undone in no guaranteed order

BPMN asks for the reverse order here. Default compensation undoes the activities in the opposite order of the one
they ran in, and this engine tries to: it sorts the compensation subscriptions by the time they were created and
signals them newest first. It misses when two activities were compensated within the same millisecond. That time is
a `java.util.Date` and the sort is stable, so the two subscriptions keep the order the activities ran in. Measured
on 7.24, the same test produced both orders within an hour, depending on whether the clock ticked between the two
activities. So where the undoing only works in one order, the model has to draw that order.

What the engine does keep to is that the handlers run one after the other. It creates a compensating execution per
handler first and then signals them one at a time, so the second handler starts once the first one returned. They
also share one transaction, see [A compensation runs in one transaction](#a-compensation-runs-in-one-transaction).

Both tokens exist from the moment the throw event runs all the same, which is why the deployment reports
compensation as [two writers on one workflow aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#two-writers-on-one-aggregate).
A handler which waits, a user task among them, keeps its token while the next handler is started, and your
application may then complete two of them in transactions which overlap.

## A compensation runs in one transaction

Every service-like task of a model gets a job here and therefore a transaction of its own, and a compensation
handler is the one place where the engine does not follow. It starts such a handler outside the normal flow, where
no job is created, so every handler a throw event starts runs in the transaction of that throw event. This adapter
writes `asyncBefore` on the handler like on any other service task and the engine ignores it there.

Measured on 2026-10-01 against the pinned engine 7.24.0, with a throw event compensating two finished service
tasks:

- both handlers ran in the same command context, which is the engine's own unit of work, and ONE commit covered
  the two of them,
- the two activities they compensated ran in a transaction each, so the flags do work where the engine makes a job
  of an activity,
- the workflow never held more than one job at a time, and with the job executor running both handlers ran on one
  thread,
- a handler which threw sent the other one back to work. The engine rolled the whole compensation back, counted
  one retry off the single job and ran both handlers again on the next attempt.

So five handlers and their side effects share one transaction, and the work of the first four is only as safe as
the fifth. The deployment says so for every compensation throw event it finds, naming the event and the handlers
it starts, and it is a warning rather than a refusal: the model is right and no flag of this adapter changes what
the engine does.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#5-the-adapter-changes-the-bpmn-it-deploys-and-only-in-ways-the-models-author-can-predict)
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#a-compensation-runs-in-one-transaction)

What you can change is the handler. Write it so that running it twice does no harm, and keep work this engine
cannot roll back, a call to another system above all, out of it. Camunda 8 hands out a job per handler and is
expected to answer differently, which is not measured yet.

## A standard loop is refused while deploying

Camunda 7 has no standard loop either. An activity carrying `standardLoopCharacteristics`, the marker a modeller
draws to repeat one activity while a condition holds, deploys in the engine without a word and then runs exactly
once. Measured on 7.24 with a loop condition of `${true}` and a loop maximum of 3: the activity ran once, the workflow
ran to its end, and the engine wrote nothing above DEBUG about any of it. The string appears in `camunda-engine` only
in the BPMN schema file the jar ships, in no class of it, and `BpmnParse` reads `multiInstanceLoopCharacteristics`
alone.

Neither Camunda engine implements the marker, and both keep quiet about it, which is why the same entry stands on
the
[Camunda 8 Deviations page](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Deviations#a-standard-loop-is-refused-while-deploying).

The adapter closes the gap. It refuses a model with a standard loop while deploying it, where a `@WorkflowService`
class claims the process, and the boot ends there. The message names the activity, the BPMN process and the workflow
module, and it names the two forms which do repeat an activity: a loop in the sequence flow, or a multi-instance
activity, where `@MultiInstanceElement`, `@MultiInstanceIndex` and `@MultiInstanceTotal` work. A model which deployed
in version 1 does not deploy any more, see
[the upgrade notes](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/UPGRADE.md#a-standard-loop-in-your-model-ends-the-boot).
A process nobody claims is somebody else's model. It gets a WARN with the same words, and the boot goes on.

A version the engine already holds cannot be changed, so it is not refused. Where workflows still run on such a
version, the start logs a WARN naming the version, the activity and how many workflows are on it. A version no
workflow runs on any more is passed over.

## Quarkus: JVM mode only

The Quarkus extension does not support native images. The engine stack (MyBatis, JUEL, scripting, reflective
delegate instantiation) is reflection-heavy, Camunda never supported native images and neither do the forks, so
this will not change.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#quarkus-jvm-mode-only)

## Quarkus: no Cockpit, Tasklist and Admin

Camunda's web applications are a servlet application built on Spring, so
[they run on Spring Boot only](Cockpit-Tasklist-and-Admin). Nothing equivalent is planned for Quarkus.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#camundas-web-applications)
