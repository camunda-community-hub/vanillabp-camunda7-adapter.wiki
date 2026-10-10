Two things have to fit for this adapter: its properties and your BPMN model. Every key below is optional,
so an application which is happy with an engine on its own datasource and a tenant per workflow module
needs nothing from this page beyond the [minimal configuration](Home#minimal-configuration) and the
section about the BPMN model.

Looking for a key you had in VanillaBP 1? It is not gone from the documentation, it lives in the migration guide of
the platform wiki: [Migrating from VanillaBP 1 to 2](https://github.com/vanillabp/adapter-platform-integration/wiki/Migrating-from-version-1#key-by-key).

1. [The adapter's properties](#the-adapters-properties)<br>
   Every key of `vanillabp.adapters.<id>.*`, what a handler may assume about its thread, letting an idle engine go quiet, and creating the engine tables yourself.
1. [The BPMN model for Camunda 7](#the-bpmn-model-for-camunda-7)<br>
   What your model has to carry so this engine wires it, what the adapter puts in for you, which process a
   message starts, what a task of a called process is told about the iteration it runs in, and the listeners
   it serves only where you ask for it.
1. [Decision tables](#decision-tables)<br>
   How a business rule task finds the decision your module brought, and what the result looks like to your code.
1. [What reaches the engine](#what-reaches-the-engine)<br>
   The shared values as process variables, when they are written, where the name of a workflow is kept, and what
   a workflow started under VanillaBP 1 still reads. What this engine makes of a value it has no type for is a
   page of its own,
   [What becomes of a shared value](What-becomes-of-a-shared-value).
1. [Keeping workflow modules apart](#keeping-workflow-modules-apart)<br>
   What the three name-clash-avoidance modes deploy on Camunda 7, what this engine asks for in return,
   what the start asks it about the names you deploy, and when two workflow modules using one BPMN
   process id end the boot.
1. [Choosing the datasource](#choosing-the-datasource)<br>
   Which datasource the engine runs on, and what an own one changes about deduplicating deliveries.
1. [Several engines side by side](#several-engines-side-by-side)<br>
   Two adapter ids of this type in one application, per platform, and the case where they share one datasource.
1. [The versions this engine still holds](#the-versions-this-engine-still-holds)<br>
   What the boot asks about older process versions, which methods a workflow of an older version reaches, and
   how to stop it asking about the ones you retired.

## The adapter's properties

The adapter is configured at VanillaBP's canonical per-adapter location
`vanillabp.adapters.<id>.*`, where `<id>` is the id of the adapter instance (see
[Configure the adapters](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-adapters)).
All keys below are optional, including `type`, as long as the adapter id IS the type (see
[Minimal configuration](Home#minimal-configuration)):

```yaml
vanillabp:
  prioritized-adapters:
    - c7
  adapters:
    c7:
      type: camunda7   # only needed because the id 'c7' is not the type
      # create/upgrade the engine schema on boot (engine values, e.g. true, false,
      # create-drop); default: true
      database-schema-update: true
      # engine-wide default history time-to-live (Camunda 7.24 rejects deployments
      # of processes without one); default: P180D; a process may override it via
      # camunda:historyTimeToLive
      history-time-to-live: P180D
      # OPTIONAL: the name of an APPLICATION-PROVIDED datasource this id's engine
      # runs on - see 'Several engines side by side' below
      data-source-name: legacy
      # OPTIONAL: the job executor waits until the next job is due instead of polling
      # every 5 to 60 seconds - see 'Letting an idle engine go quiet' below
      sleep-until-something-is-due: true
```

| Key | Default | Description |
|---|---|---|
| `type` | the adapter id | must be `camunda7`; may be omitted if the adapter id already IS `camunda7` |
| `database-schema-update` | `true` | create/upgrade the engine schema (`ACT_*` tables) on boot; engine values apply (`true`, `false`, `create-drop`, …). Disable it if the schema is managed manually - see [Creating the engine tables yourself](#creating-the-engine-tables-yourself) |
| `history-time-to-live` | `P180D` | engine-wide default history TTL. Camunda 7.24 rejects deployments of processes without one; a process may still override it via `camunda:historyTimeToLive`. Once the engine cleaned an ended workflow up, viewing it raises the guiding `WorkflowNotFoundException` |
| `data-source-name` | — | name of an application-provided datasource this engine runs on. Required when the application provides several datasources, and one of the two ways to keep several adapter ids distinct. Read the caveats below |
| `accept-unscoped-identifiers` | `false` | states that your identifiers are unique across all workflow modules, which silences the WARN logged wherever the mode `none` applies. The default mode is `by-adapter`, see [Keeping workflow modules apart](#keeping-workflow-modules-apart) |
| `tenant-id` | — | names the Camunda tenant used by the name-clash-avoidance mode `by-adapter` (default: the workflow module id, the version-1 behavior). May be set for one workflow module instead of for the whole adapter (`vanillabp.workflow-modules.<module>.adapters.<id>.tenant-id`), which is how a single module gets a scope of its own. Configuring it while no level uses `by-adapter` fails the boot, because the deployment would ignore the name |
| `table-prefix` | — | prefix of the engine's database tables (engine setting `databaseTablePrefix`), which lets two adapter ids share ONE datasource while running separate engines. The tables of the prefix have to exist and `database-schema-update` has to be `false` - Camunda does not create prefixed tables, see [One datasource, two engines](#one-datasource-two-engines) |
| `sleep-until-something-is-due` | `false` | the job executor waits until the next job is due instead of polling every 5 to 60 seconds, and a transaction which writes a job wakes it. It needs one database index and it changes the order jobs are acquired in, see [Letting an idle engine go quiet](#letting-an-idle-engine-go-quiet) |
| `db-metrics-reporting` | follows the key above | whether the engine's metrics reporter writes its counters to the database every 900 seconds. Unset it stays on while the executor polls and goes off once the executor is allowed to wait, so a waiting engine is not woken by its own metrics |
| `allow-listeners` | `false` | whether a `camunda:executionListener` of your model is served by a `@WorkflowTask` method. Off means a model carrying such a listener does not boot, and the message says what to do; on means one method per listener, with everything the switch costs you. Settable per workflow module and per workflow as well, see [Listeners somebody modelled](#listeners-somebody-modelled) |

Retries are the engine's business rather than the adapter's: the job executor retries a failed task three times by
default, and `camunda:failedJobRetryTimeCycle` in the model configures it per task. The adapter contributes no
task-scoped keys: of VanillaBP's
[four-level configuration pattern](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#task-scoped-adapter-configuration)
the three levels above a task are what is read here, and a value written at task level resolves nothing.
[`serialization-format`](What-becomes-of-a-shared-value#what-your-application-can-say-about-it) and
`allow-listeners` are resolvable down to a single workflow, `tenant-id` down to a
workflow module, and `sleep-until-something-is-due` sits at the adapter level alone, because a job executor is
one per engine.

That also answers what happens when the aggregate cannot be saved because another branch of the workflow changed
it meanwhile
([two writers on one aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#two-writers-on-one-aggregate)):
the job fails, the executor retries it as configured, and an incident is created once the attempts are used up.
The embedded engine owns the transaction while it delivers a task, whichever datasource the adapter id runs on, so
the conflict fails THAT transaction and VanillaBP never sees it: the guiding message the platform logs for a
conflict in a transaction of its own stays out here, and Cockpit shows the incident instead.


### What a handler may assume about its thread

Camunda 7 runs inside your application, and it delivers work in two ways. A workflow which a caller starts or
continues runs in that caller's thread and in that caller's transaction, so the `@WorkflowTask` methods behind an
asynchronous continuation are the engine's business rather than the caller's. Those are picked up by the engine's
**job executor**, a pool of its own with three threads by default, and everything you should know about it:

- a `@WorkflowTask` method occupies one job executor thread for as long as it runs, and blocking there delays the
  timers, the asynchronous continuations and the retries of every workflow of that engine;
- there is one such pool per adapter id, because each id runs its own embedded engine;
- **jobs of ONE workflow instance do not run at the same time**, as long as you leave the engine's default alone:
  Camunda 7 marks such a job exclusive (`camunda:exclusive`, `true` unless a model says otherwise), so a second
  branch of the same instance waits instead of racing the first. That makes two writers on one workflow aggregate
  rarer here than on a remote BPMS without making them impossible, since your own API calls write the aggregate
  outside the engine's threads anyway;
- the handler shares the engine's transaction, so it holds the database connection of that transaction while it
  runs. Size the pool against the connection pool rather than against the CPU.

The adapter does not expose the pool size as a property today. If you need to change it, say so and it becomes one;
until then the engine's defaults apply.

Camunda 8 answers this question differently, since its cluster hands work to polling workers outside your
application. If you move between the two, read the same section of the
[Camunda 8 wiki](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Home#what-a-handler-may-assume-about-its-thread)
rather than assuming VanillaBP behaves the same everywhere.

### Letting an idle engine go quiet

The job executor of the section above does not wait between two cycles, it polls: every 5 seconds, widening to 60
while nothing happens, and every one of those cycles is a database command. An application which spends most of its
life waiting for a timer pays for that, and on a database billed by active use it is a bill for doing nothing.

One key per adapter id changes it:

```yaml
vanillabp:
  adapters:
    c7:
      sleep-until-something-is-due: true
```

A cycle which found nothing then asks the engine for the one job with the earliest due date still ahead and waits
until exactly that moment. An engine holding no job at all waits until somebody wakes it, and every commit of this
application does that waking: starting a workflow, correlating a message, completing a task, sending a signal, a
continuation the engine wrote for itself and a request to Cockpit or to the REST API all shorten the wait. So a
timer is not served later than without the key, it is served at its due date, and the cycles in between are gone.

Careful with what this is. It is not an immediate wake-up for new jobs, because the engine has always done that by
itself for a job which is due now. And it is not a longer polling interval, which would make a timer late without
making the polling stop.

#### The one index you have to add

Where the key is on, jobs are acquired by due date. The engine does not do that by default, and waking for the
earliest due job while acquiring in an unrelated order would pick the wrong job as soon as more are due than one
cycle takes. That order wants a database index on the due date of `ACT_RU_JOB`, and only you can create it in your
database:

```sql
CREATE INDEX ACT_IDX_JOB_DUEDATE ON ACT_RU_JOB(DUEDATE_);
```

Camunda explains the background under
[the job order of job acquisition](https://docs.camunda.org/manual/7.24/user-guide/process-engine/the-job-executor/).
The startup log asks you for this index as well, so nobody has to find this page first. The engine's
`jobExecutorPreferTimerJobs` is left as it is, because a preference between kinds of job is a different question
from when to wake up.

#### What a wake-up can cost at worst

A wake-up which arrives after a cycle read the database is kept and ends that cycle's wait, so the longest a job
can sit unserved because of this key is the acquisition cycle which is already running. That matters because the
wait here is not an interval: it reaches to the next due date, and to a year where the engine holds no job at all.
Camunda's own loop drops a wake-up which lands between reading its flag and going to sleep, and pays one idle
interval for it; this adapter keeps it instead, because the same loss here would be the whole wait.

One case stays outside that promise, and it is the one below: a job written by another application against the
same engine reaches nothing here, so it waits for the next due date this node already knew about.

#### The metrics reporter goes quiet as well

The engine's metrics reporter owns a timer of its own and writes its counters through a database command every 900
seconds, which would wake this engine four times an hour and give most of the saving back. Where the key is on,
that writing stops. The counters are still kept in memory, so what Cockpit shows of the running engine is
unaffected; only the `ACT_RU_METER_LOG` rows stop. An application which needs them written says so:

```yaml
vanillabp:
  adapters:
    c7:
      sleep-until-something-is-due: true
      db-metrics-reporting: true
```

#### VanillaBP keeps polling, though

A quiet engine does not make a quiet database on its own. Two things of VanillaBP's own still ask the database on
a schedule, and the startup log names them so you do not go looking in the engine:

- the phase-two outbox asks its store every `vanillabp.outbox.poll-interval`, 10 seconds by default;
- the retention cleanup of the task delivery log runs once an hour.

A developer who switches the key on and watches their database sees those two. Until they sleep as well, a quiet
database still sees VanillaBP rather than this engine.

#### A second application on the same engine

This is the case the key does not cover. A job another application writes is committed in another process, which
reaches nothing here, so a node waiting on a due date computed before that write learns about the job when its own
question next runs. Two applications against one engine is not a setup this adapter supports anyway. Several nodes
of ONE application are fine: the node which writes a job is awake by definition and serves it itself.

### Creating the engine tables yourself

An application whose schema is applied by Liquibase or Flyway sets `database-schema-update` to
`false` - and then needs the statements. They come with the engine, not from VanillaBP, because the
engine version decides what is correct:

- **Liquibase:** `camunda-engine-<version>.jar` ships
  `org/camunda/bpm/engine/db/liquibase/camunda-changelog.xml`, a baseline changeset plus one
  changeset per engine upgrade, with the database chosen by a `dbms` property. Include it from the
  classpath instead of copying it, and the next engine version brings its own upgrade changesets
  along.
- **Flyway:** the plain scripts sit next to it under `org/camunda/bpm/engine/db/create/`, one per
  database and engine component. Apply them with a Flyway instance of its own (own history table),
  the same way [VanillaBP's own tables](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#creating-the-tables-with-liquibase-or-flyway)
  are applied.

Two things this does not cover. The engine keeps its own version bookkeeping in `ACT_GE_SCHEMA_LOG`,
which stays the engine's business. And with `table-prefix` neither artifact fits as it is: Camunda's
statements carry fixed table names, so a prefixed schema has to be produced by transforming them -
see [One datasource, two engines](#one-datasource-two-engines).

The tables VanillaBP itself needs are a separate matter and documented in the
[platform wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#creating-the-tables-with-liquibase-or-flyway).

## The BPMN model for Camunda 7

Model with the [Camunda Modeler](https://camunda.com/download/modeler/) (Camunda 7 / *Platform* diagrams). The
BPMN elements and attributes Camunda 7 supports are documented in the
[Camunda 7 BPMN 2.0 reference](https://docs.camunda.org/manual/7.24/reference/bpmn20/). What VanillaBP expects of
the model:

| Element | What names the task definition | Notes |
|---|---|---|
| service, send, business-rule and script task | the **Expression** `${myTaskDefinition}` or the **Delegate expression** | the expression text is the `@WorkflowTask` method's task definition, which defaults to the method name |
| a task whose method declares `@TaskId` | the **Delegate expression** `${myAsyncTask}` | an *Expression* task completes when the expression returns and could never stay open, so the application does not start: the message names the task, the process, the module and this remedy |
| user task | the **`camunda:formKey`** | a `@WorkflowTask` method is its notification handler, and a user task of a claimed process needs one, as in VanillaBP 1, or `implemented-externally: true` where a task list works it off ([a task something else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves)) |
| message catch event, message boundary event, receive task | the message name | nothing else has to be modelled: the adapter correlates by business key |
| message start event | the message name | `startWorkflowByMessage` starts only the process of its own `ProcessService`, see [A message starts its own process](#a-message-starts-its-own-process) |
| business rule task calling a decision | **nothing** | it names a `camunda:decisionRef` instead, and the engine serves it: no `@WorkflowTask` method is expected, see [Decision tables](#decision-tables) |
| an execution listener you modelled | the **Expression** or the **Delegate expression** | served only where `allow-listeners` says so, one method per listener, see [Listeners somebody modelled](#listeners-somebody-modelled) |

A method may name the BPMN ELEMENT instead of the task definition: `@WorkflowTask(id = "IW_Task")` serves the
element with that id, whatever the model wrote on it. That is the wiring to reach for where the task definition is
not stable, an expression above all, and it is the only one a user task with a form key has: the form key IS the
task definition there, and a form key is the form's name rather than the method's. Both wirings are accepted while
your application boots and both are served while a workflow runs.

Beyond that the model needs less than a Camunda application usually carries, because the workflow aggregate rather
than process variables is the source of truth:

- **Expressions** in gateway conditions, timer definitions and multi-instance collections (`${riskAcceptable}`,
  `${items}`) resolve against the workflow aggregate identified by the business key (getter, then boolean getter,
  then field). Spring beans stay resolvable on Spring Boot. No process variables have to be set for them.
- **Input/output mappings** are only needed where a `@WorkflowTask` method declares a `@TaskParam`.
- **Correlation ids** ([`correlateMessage(aggregate, messageName, correlationId)`](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation#correlation-ids-several-occurrences-of-the-same-message))
  are matched by the version-1 local-variable convention: the scope waiting for the message carries a LOCAL
  variable named `<primary bpmnProcessId>-<messageName>` holding the expected id, typically set at the
  multi-instance body which creates one catch event per element. Only executions whose variable matches receive
  the message.<br>
  *Primary* is the word to read twice. The name is built from the workflow service's primary process, the one its
  `bpmnProcess` names, and never from the process the catch event happens to sit in. A message caught inside a
  called process therefore carries the id of the calling one:

  ```java
  @WorkflowService(
      workflowAggregateClass = Order.class,
      bpmnProcess = @BpmnProcess(bpmnProcessId = "OrderProcess"),
      secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "ShipmentProcess"))
  ```

  An event waiting in `ShipmentProcess` for the message `ParcelScanned` expects the local variable
  `OrderProcess-ParcelScanned`. A modeller who reaches for `ShipmentProcess-ParcelScanned` writes a variable
  nobody reads, and the correlation matches nothing without a word anywhere. Renaming the convention would be a
  migration for every running workflow, so the name stays what version 1 made it and this paragraph is the
  remedy.
- **Correlating without an id** names only the business key, so every occurrence of that message name waiting in
  the workflow is a candidate and the engine decides which of them receives the message. Where more than one can
  wait at once, pass a correlation id rather than relying on that decision.
- **Versions** work without a prerequisite: the engine counts them upwards per process id and reports the version
  with every delivery, and a boundary of
  [`@WorkflowTask(version = ...)`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#versions-of-a-process)
  may also name the model's `camunda:versionTag`.

### A message starts its own process

`startWorkflowByMessage` starts the process of the `ProcessService` you call, and no other. VanillaBP checks the
name before anything is saved: this adapter tells it which messages start each process while your application
boots. A message which does not start that process fails with an `IllegalArgumentException`, which names the
messages which do.

The adapter keeps the same rule on its own as well. The correlation names the newest version of the process, the
same version `startWorkflow` starts. So even a message VanillaBP could not check starts no other process. If
somebody deploys a new version of the process while your application runs, the next start by message takes that
new version.

Version 1 did it differently. It handed the message to the engine, and every process with a start event for that
message started, whichever `ProcessService` you called. If your code starts a process through the `ProcessService`
of another process, call the `ProcessService` of the process the message is meant for.

Give a message start event a plain name. Camunda 7 refuses to deploy a model whose message start event has an
expression as its name, such as `${orderMessage}`.

### The iteration a called process runs in

A `@MultiInstanceElement`, `@MultiInstanceIndex` or `@MultiInstanceTotal` parameter names a BPMN element which
iterates. Camunda 7 keeps the item, the index and the total of an iteration in the execution the element hangs
below, so the adapter reads them from the execution your task runs on and from every execution above it. Nothing
has to be modelled for that and no variable has to be passed.

Every kind of task reads them, a user task included. Your method hears about a user task from a task listener, and
the task the engine hands that listener names the execution the task waits on, so a user task inside a
multi-instance element is told what a service task in its place would be told.

The reading does not stop at the process your task is drawn in. Where a call activity started that process, the
adapter carries on in the calling process and reports every level it finds on the way, the outermost first. So a
task of a called process can ask for the multi-instance element of its caller, over as many call activities as
your models nest, and a task which is itself multi-instance inside a called process is told both its own
iteration and the one of its caller.

It carries on only where the called process works on the same
[workflow aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates) as the
calling one, which is the same rule the business key follows. A process with a workflow aggregate of its own runs
a business case of its own, and what its caller iterates over says nothing about that case, so nothing of the
caller is reported to it. Its own multi-instance elements work as usual. The values are not gone from the
workflow either: Camunda 7 keeps them in the executions of the calling process, and a model which wants them in
the called process passes them the way it passes any other variable. What ends at that boundary is what the
adapter reports, and it ends there because this is where the two business cases can be told apart.

A call activity which names the process to call in an expression is read too. The process behind it is chosen
while your workflow runs, so the adapter asks about the aggregate then instead of while the model is deployed.
Your model needs nothing for that and it does not matter which of the two ways names the called process. What
does stay with the deployment is the answer for a call activity which spells the called process out: a workflow
standing in an older version of a process keeps the answer that version was deployed with, which is the answer
the workflows in it were started under.

One level cannot be answered whatever the adapter does, and your application hears about it while it boots. The
item of an iteration is the variable named by `camunda:elementVariable`, so a multi-instance element whose model
names none has no item to hand over. A cardinality-based element is the usual case of it: it iterates a number
of times and over nothing, so there is no item. `@MultiInstanceIndex` and `@MultiInstanceTotal` answer for such
an element as they do for any other.

Where a `@WorkflowTask` method asks for the item of such an element, the deployment ends the boot and names the
task, the element and the attribute your model would have to carry. Version 1 handed the parameter `null` and
said nothing, which is what this replaces. You have two ways out. Give the element a collection to walk and name
the variable its item goes into:

```xml
<bpmn:multiInstanceLoopCharacteristics camunda:collection="${items}" camunda:elementVariable="item"/>
```

Or drop the parameter and read `@MultiInstanceIndex` and `@MultiInstanceTotal`, which every multi-instance
element answers.

Nothing else is refused. An element which counts rounds deploys as before as long as no handler asks for its
item, and so does a collection whose handler only wants to know how far the iteration got. An element id your
model does not know is left alone too: the chain crosses a call activity, so a task of a called process asks for
an element of its caller, and the deployment of the caller is where that element is read.

### Listeners somebody modelled

An execution listener is a place where Camunda 7 lets your code in while the engine moves a token, and your
code there is the reason a model stops being portable: another BPMS has no listener at that element. VanillaBP
1 served such a listener with a `@WorkflowTask` method without saying so, and only on an end event and an
intermediate throw event. This version serves one on any element, and only where you ask for it:

```yaml
vanillabp:
  adapters:
    c7:
      allow-listeners: true
  workflow-modules:
    loan-approval:
      adapters:
        c7:
          # a workflow module may deviate
          allow-listeners: false
      workflows:
        LoanApproval:
          adapters:
            c7:
              # and so may a single workflow
              allow-listeners: true
```

The most specific configured value wins, in both directions, so the module above serves no listener while
the one workflow does. There is no level per task: that level is keyed by a task definition, and whether a
listener becomes a task at all is what this key decides. A value written there is reported and changes
nothing.

What gets served is a listener whose implementation is an **Expression** or a **Delegate expression**, and
the expression text is the task definition, exactly as for a service task:

```xml
<bpmn:endEvent id="orderArchived">
  <bpmn:extensionElements>
    <camunda:executionListener event="end" delegateExpression="${archiveOrder}" />
  </bpmn:extensionElements>
</bpmn:endEvent>
```

```java
@WorkflowTask(taskDefinition = "archiveOrder")
public void archiveOrder(
    final Order order) {

  order.setArchived(true);

}
```

A listener is served only where a method names its task definition. That is what keeps the switch from
taking anything away: with Spring or CDI a delegate expression is resolved against your application
context, so `${auditTheOrder}` naming a bean of your own which implements Camunda's `ExecutionListener`
is an ordinary Camunda 7 model and VanillaBP leaves it exactly where it is. Name the task definition, not
the element: `@WorkflowTask(id = "<element id>")` names the element, and one element may carry a task and
a listener at once.

One method serves one event of one element, and the event is in the wiring rather than in the method. A
`@TaskEvent` parameter receives `CREATED` whenever the modelled listener fires, whatever event you picked
for it, and `CANCELED` when the element the listener sits on is canceled. Those are the two events a
listener knows. Where a method has to tell two of your own listeners apart, model two listeners with an
expression each and write a method per expression. A `@TaskId` parameter is
refused while your application starts: a listener is notified and done, so its task can never stay open.
`TaskException` has nothing to route either, since the engine is in the middle of a transition while the
listener runs, and a method throwing it gets a message naming that instead of an incident which says
nothing.

You are told when the element is canceled, and you need no listener of your own for it. An interrupting
boundary event or a terminating end event takes the element away without a `start` listener ever firing,
so VanillaBP delivers `CANCELED` to the method serving that listener. A listener you modelled on `end`
gets none, because this engine fires an END execution listener on a cancellation too and your method
already hears the moment. A listener on a sequence flow gets none either, because a sequence flow is never
canceled. A method WITHOUT a `@TaskEvent` parameter subscribes to `CREATED` alone and hears no
cancellation, so add the parameter where the cancellation matters.

Everything your aggregate shares is written in the engine's own transaction here, so a listener method may
change the workflow aggregate like a task method does, whatever the listener and whatever its event. On the
[Camunda 8 adapter](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#the-bpmn-model-for-camunda-8)
only an execution listener on `end` writes that way: a `start` execution listener and a task listener leave
the process instance as it was, and what such a method changed reaches that cluster at the next sync point
of the workflow. Read that page too before you model a listener into something meant to run on both.

Three shapes keep your application from starting, each with a message naming the element and the way out: a
model carrying a served listener while the switch is off, two listeners of one element under ONE
expression, and a method with a `@TaskId` parameter. Where two listeners of one element carry different
expressions, both are served, one method each.

Two kinds of listener are none of this, and neither costs you a word. A listener implemented as
**Java class** or **Script** is run by the engine itself and there is nothing to match a method against.
And a **task listener** of a user task is not read at all, because the `@WorkflowTask` method of a user
task is already notified on creation and on cancellation. Version 1 refused a class or script listener on
an end event and an intermediate throw event; this version lets it be.

What the switch costs you is said on every boot, as one framed warning per workflow module naming each
served listener, the key which switched it on and the way back: move what the listener does into a task of
the model with a `@WorkflowTask` method behind it, or set the key to `false`. No key silences that warning,
because what it says stays true for as long as the listener is in your model.

## Decision tables

Put the `.dmn` files of your workflow module next to its BPMN files, below
`<module>/processes/<adapter id>`, and the boot deploys them with the processes: one Camunda deployment, one
tenant, one version step for process and decision together. Nothing has to be deployed by hand, and no property
switches it on.

A business rule task then names the decision it calls:

```xml
<bpmn:businessRuleTask id="rate"
    camunda:decisionRef="creditRating"
    camunda:decisionRefBinding="deployment"
    camunda:mapDecisionResult="singleEntry"
    camunda:resultVariable="rating"/>
```

`decisionRefBinding="deployment"` is worth setting: it pins the task to the decision of the same deployment, which
is the one your module just brought. The default `latest` works too and picks whatever the engine holds as newest.

What comes back is a process variable like any other, so reading it in Java needs no DMN knowledge at all - an
input mapping on the following task and a `@TaskParam` parameter:

```xml
<bpmn:serviceTask id="read" camunda:expression="${readTheRating}">
  <bpmn:extensionElements>
    <camunda:inputOutput>
      <camunda:inputParameter name="rating">${rating}</camunda:inputParameter>
    </camunda:inputOutput>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

```java
@WorkflowTask(taskDefinition = "readTheRating")
public void readTheRating(
    final Order order,
    @TaskParam("rating") final String rating) {

  order.setRating(rating);

}
```

Where the decision only steers the model, a gateway condition reads the variable and no Java code is involved.

Two things to know about the task itself. A business rule task with a `decisionRef` expects NO `@WorkflowTask`
method: the engine evaluates the decision, so the wiring validation leaves that task alone. A business rule task
wired by an expression is an ordinary VanillaBP task and is validated like a service task.

And under
[`name-clash-avoidance: use-prefix`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided)
the decision ids of your files are rewritten like the process ids, and the `camunda:decisionRef` of the tasks
calling them is rewritten with them, so both sides keep naming the same decision. A `decisionRef` you write as an
expression gets the prefix in front of it, so `${whichDecision}` reaches the engine as
`my-module__${whichDecision}` and your expression still picks a decision of your module. Camunda 7 reads the
attribute as one expression and composes the id from both parts, which is what a `camunda:calledElement` written
as an expression does as well. A task pointing at a decision your module does NOT deploy breaks under that mode:
the reference is renamed here, the decision in the engine is not. Deploy the decision with the module, or stay
with the tenant isolation of `by-adapter`.

## What reaches the engine

**Everything, unless you exclude it.** Since VanillaBP 2.0 this adapter shares like every other BPMS: the values
of your workflow aggregate are written as Camunda process variables, and the engine evaluates its expressions
against those variables. Being embedded is no reason to do it differently - a model which reads something else
works here and breaks on every remote BPMS, which is exactly what `@SyncWithBPMS` exists to prevent. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#1-the-workflow-aggregate-is-shared-as-process-variables---the-version-named-for-the-removal-superseded-by-decision-25)

What is shared follows the platform's rules (see
[workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)):
an aggregate carrying no annotation shares every readable attribute, and an application which minimizes annotates.
Readable means a getter: `getX()` with any return type, or `isX()` returning `boolean` - never a field without one.
VanillaBP never reads the variables back; the aggregate stays the source of truth.

The values are written at every point the adapter talks to the engine on your behalf: starting a workflow (also by
message), **completing a `@WorkflowTask` method** - including the path a `TaskException` takes through an error
boundary event - completing or cancelling an asynchronous task, completing or cancelling a user task, correlating a
message, and `aggregateChanged`. The task completion is the one that matters most: a gateway right behind a service
task decides on what that task just computed. A broadcast signal is the exception and carries nothing, because it
reaches workflows of other aggregates.

`ProcessService#aggregateChanged(aggregate)` writes the shared values at the process instance,
`aggregateChanged(aggregate, taskId)` at the scope the task runs in. **This is what makes conditional events
usable on Camunda 7**, since the engine evaluates a waiting condition when a variable of its scope or of a parent
scope changes. A called process is a process instance of its own here, with variables of its own, so
`aggregateChanged(aggregate)` writes into every called process which works on the same aggregate as well. A
condition waiting in a called process sees the push like one in the caller. Where your aggregate shares nothing at all, VanillaBP writes a technical variable
`vanillabpAggregateChanged` holding the time of the push, purely so that a change happens.

What becomes of a value this engine has no variable type for - a nested one, or a number it cannot store as itself -
is [What becomes of a shared value](What-becomes-of-a-shared-value), together with the `serialization-format`
property and the dataformat it asks you to put on the classpath.

### Where the name of a workflow is kept

Camunda 7 has a business key, and that is where this adapter keeps the name of a workflow. The name is the id of
your workflow aggregate. Your application assigns it and the engine only holds it. What VanillaBP makes of the
name it finds in a key is the platform's rule and is written down there:
[Starting workflows](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#how-vanillabp-tells-the-two-apart).

With Cockpit open that makes one search enough: an instance found by its business key is the workflow of the
aggregate carrying that id. The value is the same on every version of your models. It is also the same for a
workflow you took over from VanillaBP 1, which carries its id in the business key and in no variable at all.

The key is written wherever a workflow starts. Your own start writes the aggregate's id into it. A workflow the
engine started on its own arrives with no key, your `@WorkflowStartedByBpms` method names it, and the adapter
writes that name into the key in the same transaction which created the instance. That is worth an INFO line,
once per workflow: the application would otherwise hear of the workflow only when its first task arrives.

A called process arrives with no key as well, where a call activity named it in an expression. Nothing could be
written onto such a call activity while the model was deployed, so the adapter asks while your workflow runs
whether the called process works on the aggregate of its caller. Where it does, the instance goes by the caller's
name. No `@WorkflowStartedByBpms` method is asked for there and no INFO line is written, because this is the same
business case and not a start of its own.

A key somebody else chose is refused. The instance then carries a name no workflow aggregate of yours has, the
start fails with a message naming that key and both ways out, and the engine does with the failure what it does
with any failing listener.

### Migrating from an adapter which read the aggregate live

Until VanillaBP 2.0 this adapter resolved expressions by reading the workflow aggregate directly, which is why
workflows started with an older version carry no variables. Those workflows keep running: where the engine has no
variable of that name, the adapter still reads the aggregate and logs once what it did, naming the attribute and
the way out. Two things it also covers, both of which the sharing rules do not: an attribute readable only as a
field, and an `isX()` method returning something other than `boolean`.

**The fallback will be removed, and no version is named for that. Ask the VanillaBP team if you need a date.** What
you can watch instead is in your own log. The adapter names every attribute it answered live, and once an hour
it says how many workflows the fallback served since the application started. That number falls on its own: a
workflow stops needing the fallback as soon as it reaches the next point where the adapter writes the shared
values. A number which keeps growing means new workflows run into the same gap, and then a model of yours reads
something the aggregate does not share.

While the application starts, the adapter reports the expressions of your models which read a path the engine
holds nothing at, one WARN each: the element, the expression, the segment the path stops at, what this engine will
do with the resulting null and the fix. It reads the whole path, so `${order.customer.address.city}` is judged
segment by segment rather than by its first name alone. A model which reads only shared values produces nothing, and no
deployment ever fails over the check.

The sentence about the outcome is the part worth reading, because the same null costs very different things here:

| Where the expression sits | What this engine does with a null |
|---|---|
| a sequence flow condition, gateway with a default flow | the workflow quietly continues along the default flow |
| a sequence flow condition, gateway without one | an incident, because no outgoing flow can be selected |
| the condition of a **conditional event** | the condition is answered with false and the event waits for good, with no incident and no log line |
| the completion condition of a multi-instance element | every instance runs and the element ends as if it had done its work |
| a timer, a multi-instance cardinality or collection | an incident naming what the placement wanted instead |

The conditional event is the reason this check reads a path at all. Camunda 7 evaluates such a condition through
`tryEvaluate`, which answers false rather than failing, so a broken condition looks exactly like one which is not
satisfied yet and the boot log is the only place it is ever mentioned.

Where the check stops: it reads the DECLARED types of a path and says nothing wherever they cannot decide, so a
`Map`, an interface, an abstract type or a collection without an element type. It judges no method call either, so
`${order.getTotal()}` and `${order.status.name()}` are missing from the report although both stop working on 2.0.
Those two are LOUD at runtime, an incident naming the expression and the class it looked at, which is why they are
left to the engine. And the fallback is promised only where it exists: a top-level name is still answered from the
live aggregate, an expression reading past the first dot never was.

The one place variables ARE read is `@TaskParam`: such a parameter is taken from the task's input mapping, which
is the model handing something over on purpose.

## Keeping workflow modules apart

How the modules are kept apart is decided by the
[name-clash-avoidance mode](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided) [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#3-workflow-modules-are-kept-apart-by-scoping-the-identifiers):

| Mode | Deployment |
|---|---|
| `by-adapter` (default) | the **workflow module ID becomes the Camunda tenant ID**, the version-1 behavior; `tenant-id` overrides the name, for the whole adapter or for one workflow module |
| `use-prefix` | deployed **without a tenant**; instead the adapter prefixes process ids, call-activity references (`camunda:calledElement`), decision ids and the `camunda:decisionRef` of a business rule task, message names, signal names, escalation codes and error codes with the workflow module id. Task definitions are NOT prefixed: they are resolved within the process, so nothing subscribes to them engine-wide |
| `none` | deployed without a tenant and without prefixes, so your identifiers have to be unique across modules |

`by-adapter` is the default because version 1 deployed every workflow module into a tenant named after it, so an
application upgrading without touching its configuration finds its running workflows again. It costs nothing on this
engine: a tenant id is an attribute of the deployment, so any name is accepted and nothing has to exist. Two other
ways are open here, prefixed identifiers or an engine of its own per module (`data-source-name`, `table-prefix`), and
while `none` applies the adapter logs a WARN per workflow module naming exactly these options.

If the identifiers really are unique, the usual case for a single workflow module, say so once and the warning is
gone (a DEBUG line remains):

```yaml
vanillabp:
  adapters:
    camunda7:
      accept-unscoped-identifiers: true   # yes: unique across all workflow modules
```

This is an acknowledgement, not a log-level setting: with a wrong one, two workflow modules address the very same
process definitions and tasks and nothing says so any more.

A tenant does not have to exist in Camunda 7, it is an attribute of the deployment and of everything below it. But
if your application registers tenants (`IdentityService#newTenant`) and the one VanillaBP deploys into is not among
them, the adapter WARNs: the deployment works, and nobody is authorized for those workflows.

### Two workflow modules using the same BPMN process id

This is the one name clash which loses a model, so it ends the boot instead of warning. Whether two modules using one
process id are a clash at all depends on where they land in the engine, and VanillaBP asks the adapter about that: the
adapter resolves the tenant of each of the two modules the way it resolves the one it deploys under, and compares the
two names.

The default answers for itself. Every workflow module has a tenant named after it, the two names differ, and the same
process id lives once per module without anything in the way. The mode `use-prefix` is just as clear: the prefix
carries the module id, so the two keys are not equal to begin with.

One `tenant-id` for the whole adapter is the case to watch, because every workflow module is then deployed into that
one tenant. Two modules declaring the same process id really do reach one process definition key, Camunda 7 keeps one
definition under it and loses the other, and the boot of the SECOND module ends with both modules, both process ids
and the shared key named. Give one of them a tenant of its own:

```yaml
vanillabp:
  adapters:
    c7:
      tenant-id: shared-tenant
  workflow-modules:
    loan-approval:
      adapters:
        c7:
          tenant-id: loan-approval   # this module alone gets a scope of its own
```

No tenant counts as a scope here as well. A workflow module under `use-prefix` or `none` reaches the engine without
one, so two such modules are NOT kept apart by the engine, while one of them against a module in a tenant is. Mixing
the modes per workflow module is what produces that, and the refusal then names the mode of each side and the property
which set it.

### What the start asks the engine about your names

A mode keeps the workflow modules of YOUR application apart. It says nothing about a name somebody else deployed
into the same engine before you, and from then on the engine alone decides which side a start or a message reaches.
So every start asks, once per workflow module and right after the deployment, and what comes back is a WARN naming
both sides and the change which frees the name.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#17-the-engine-answers-for-a-process-id-and-a-decision-id-and-the-deployment-stamp-is-only-a-hint)

The engine answers for two of your identifiers, and they are the two it keeps in its repository:

| Identifier | What is asked | What it costs |
|---|---|---|
| BPMN process id | every process of the module in one statement, including suspended definitions and every version the engine holds | one query per workflow module |
| DMN decision id | one statement per decision, because a decision query takes no list of keys | one query per decision of the module |

A message name, a signal name, an error code and an escalation code live in your BPMN models, and the engine keeps
no index of them. Reading one model per version it holds would make your start slower every year you run, so that
is not asked. Where the models are read anyway the question is free, and there it is asked: the names your current
models declare are compared between your own workflow modules, and the names of a version the engine still holds
come out of the model the
[check of older versions](#the-versions-this-engine-still-holds) reads in any case. Task definitions are no
question on Camunda 7 at all, because they are resolved inside the process and nothing subscribes to them
engine-wide.

Whether a finding really is somebody else is what the Camunda deployment says, and it says it only half. Every
VanillaBP version deploys a workflow module under the module's own id as the deployment name, version 1 included,
so:

- a definition from a deployment named after your workflow module is your own history, also the one version 1 left
  behind, and you are not told about it;
- a definition deployed under another name is reported, and the deployment source says how sure VanillaBP is. A
  source of `camunda7:<adapter id>` means another adapter id or another workflow module, which may be your own
  application during a BPMS migration, and the warning says that it cannot tell; any other source was written by
  something else, a modeller or an application deploying its models itself, and the finding is certainly foreign;
- a second application which deploys a workflow module of the same id stays invisible. No column of the engine's
  deployment table names an application.

Nothing of this fails a deployment, and there is no key to switch it on or off. A finding is a warning because
whoever holds the name may be an application which runs correctly, and ending your start would not help it. If the
engine does not answer a question, the start carries on and says so at DEBUG.

## Choosing the datasource

The engine runs on the application's **default datasource**. That is the embedded-engine guarantee: engine state
commits and rolls back together with your business data, without any configuration.

As soon as the application provides **more than one datasource**, VanillaBP does not guess (not even a `@Primary`
bean decides it, since an embedded engine writes its `ACT_*` tables into whatever database it gets). The boot fails
with a guiding message listing the available datasources, and `data-source-name` names the one to use.

The application's default datasource has no name of its own, so it is named by the **reserved value `default`**:

```yaml
vanillabp:
  adapters:
    c7:
      data-source-name: default   # the application's default datasource
    c7-legacy:
      type: camunda7
      data-source-name: legacy    # a second, application-provided datasource
```

`default` lets the engine share the application's datasource, which is what makes task delivery run in one
transaction with your business data. Any other name is a separate datasource, and an engine there **cannot join
your transaction at all** — its commands commit on an adapter-internal transaction manager. For operations which
progress a workflow the difference no longer matters: every adapter id runs them after the commit, through the
[phase-two outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox),
idempotently and with the at-least-once residual window every outbox-based operation has (see
[Transactional behavior](Transactional-behavior)). What an own datasource still changes is the INBOUND direction:
task delivery no longer shares the transaction with your business data, which the section below is about. Every
Camunda 7 application needs a phase-two outbox.

### Deliveries are deduplicated on an own datasource, and need not be on the default one

VanillaBP remembers task deliveries so a repeated one does not run the `@WorkflowTask` method again
([a repeated
delivery](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)).
On the default datasource Camunda 7 needs none of it: the handler runs INSIDE the engine's own transaction, so
aggregate changes and engine state commit or roll back together, and a job the engine delivers again proves that
nothing was committed. There is no result to remember there.

On an engine with its **own** datasource the two commits are no longer one: your aggregate is committed before the
engine's job is, and a job which fails afterwards is handed out again with that work in place. There the adapter
names each delivery by the id of the job at hand and the core answers the repetition from its record, which is
what the platform does for every remote BPMS. Two things stay yours in that mode, a user-task notification and
everything a handler does outside its transaction; both are in
[Transactional behavior](Transactional-behavior#what-an-engine-on-its-own-datasource-changes-here).

You can switch the deduplication off per adapter id, workflow module, workflow or task with
`vanillabp.adapters.<id>.deduplicate-deliveries: false`, which states that your handlers carry a repetition
themselves. An application without a delivery log is told so once while booting, and behaves as it did before.

Those records live in your application's database, in `VANILLABP_TASK_DELIVERY` next to the workflow aggregates,
which matters the day you replace that engine's schema while keeping the adapter id: job ids start over, so a
record of the old schema can answer a delivery of the new one. What to do then is the same step every rebuilt
backend needs, and it is written once on the platform wiki
([replacing the backend of a BPMS](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)).
On the default datasource no job id is ever written down, so nothing of this applies there. A record IS written
there, one per delivery, and it answers no repetition: what it holds is the adapter id and the kind of id the task
id is, which is what a later call about that task reads. Such a record is not renewed, so it lives for
`vanillabp.delivery.retention` counted from the moment your handler ran. The same holds for a user-task
notification on either datasource.

### There is no `fetch-variables` here

The Camunda 8 and Process-Engine-API adapters carry a `fetch-variables` property. It exists because a delivery
from those engines TRAVELS: unless the adapter names the variables it needs, every job respectively every task
subscription carries the whole variable scope of the process instance across the wire, which Camunda warns about
in plain words. VanillaBP names them - the variable holding the workflow aggregate's id and whatever your
`@TaskParam` parameters ask for - and the property is the way out for the rare case that list is not enough.

Camunda 7 has nobody to name them to. The engine runs in your JVM, on your database, and it hands the adapter a
`DelegateExecution` from which a `@TaskParam` is answered with `getVariableLocal(name)` while your method runs.
The engine loads a variable instance when it is touched, so nothing is copied and nothing crosses a wire, and a
shorter list would save exactly nothing. The property is therefore absent here rather than defaulted to
something.

## Several engines side by side

The same type may be configured under several ids (e.g. an old and a new Camunda 7 engine during a migration), and
**each id gets its OWN embedded engine**, named `vanillabp-camunda7-<id>`. Two embedded engines must never share
one database *and* table prefix (they would be the same engine state), so the ids have to be **distinguishable**:

- an own datasource per id (`data-source-name`), or
- one datasource and an own `table-prefix` per id, which needs a prepared schema
  ([One datasource, two engines](#one-datasource-two-engines)).

Ids which cannot be told apart fail the boot with a guiding message naming both remedies.

Setting up datasources is the application's concern on purpose: **VanillaBP never builds its own pool**. The
key `data-source-name` is identical on both platforms, only what it references differs.

### Spring Boot

`data-source-name` is the name of a `DataSource` bean. Declare it with `defaultCandidate = false` so it stays out
of by-type injection and Spring Boot's default-datasource auto-configuration stays active (the standard pattern
for additional application datasources):

```java
@Bean(defaultCandidate = false)
public DataSource legacy() {
    return DataSourceBuilder.create()...build();
}
```

### Quarkus

`data-source-name` is the name of a named Agroal datasource declared under `quarkus.datasource.<name>.*`:

```yaml
quarkus:
  datasource:            # the application's default datasource (aggregates + engine)
    db-kind: postgresql
    ...
    legacy:              # a second, named datasource for the OLD engine
      db-kind: postgresql
      ...
vanillabp:
  adapters:
    c7:
      type: camunda7     # runs on the default datasource (tasks delivered in your transaction)
    c7-legacy:
      type: camunda7
      data-source-name: legacy   # runs on its own schema
```

An unknown `data-source-name` and two adapter ids sharing one datasource fail the boot with guiding messages.

### One datasource, two engines

`table-prefix` is the other way to tell two ids apart: it sets Camunda's `databaseTablePrefix`, and the engine
then reads and writes `NEW_ACT_*` instead of `ACT_*` in the very same database. Everything the engine does at
runtime honors the prefix. Creating the tables does not, and Camunda says so itself: with a prefix configured,
`database-schema-update` creates the tables under their DEFAULT names, because the statements shipped with the
engine carry those names in every dialect. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#7-table-prefix-says-the-tables-are-already-there)

So a prefixed id runs on a schema you brought:

```yaml
vanillabp:
  adapters:
    c7:
      type: camunda7             # the engine of today, on ACT_*
    c7-new:
      type: camunda7
      table-prefix: NEW_         # a second engine in the same database, on NEW_ACT_*
      database-schema-update: false
```

The adapter asks about this while booting, before the engine exists. A prefix together with a creating
`database-schema-update` ends the boot, and so does a prefix whose tables are missing - the message names the
prefix, the datasource, the tables it looked for and the two ways on. Nothing is written to the shared database
in the meantime.

To produce the tables, take Camunda's own statements
([Creating the engine tables yourself](#creating-the-engine-tables-yourself)) and rename the objects in them. Mind
which `ACT_` names are objects: the tables are `ACT_GE_*`, `ACT_HI_*`, `ACT_RE_*`, `ACT_RU_*` and `ACT_ID_*`, the
indexes and constraints are `ACT_IDX_*`, `ACT_FK_*` and `ACT_UNIQ_*`, while `ACT_ID_`, `ACT_INST_ID_`,
`ACT_INST_STATE_`, `ACT_NAME_` and `ACT_TYPE_` are COLUMNS and keep their names. Renaming a column breaks the
first query; leaving an index name alone makes it collide with the unprefixed engine next to it. Both show up
only once something runs, which is why this belongs to whoever owns the schema - and why an id with a datasource
of its own, where the engine does all of it, is the simpler setup wherever it is possible.

## The versions this engine still holds

Camunda 7 can answer everything the [startup check of older versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#the-versions-your-bpms-still-holds)
needs, with the engine at hand and no extra configuration: which versions of a process it
holds, the model of each of them (through the repository service) and how many workflows
still run on one (through the runtime service). Fading a version out with
`vanillabp.adapters.<id>.outfaded-versions` therefore always knows what it leaves behind
here. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#10-a-start-asks-the-engine-for-numbers-and-asks-as-many-of-them-on-the-last-day-as-on-the-first)

Reading those models is also what lets you be warned about an older version whose parallel
branches write one workflow aggregate: a parallel gateway your newest model dropped keeps forking
the workflows started before it, and those workflows run longest of all. You get one warning per
BPMN process, and it names the version the elements sit in.

The same models answer which message names, signal names, error codes and escalation codes a held version declares.
A name a workflow module deployed years ago is held against what your other modules deploy today, which is the
clash described under
[what the start asks the engine about your names](#what-the-start-asks-the-engine-about-your-names). Nothing is
fetched for it: the model of that version is being read anyway.

One consequence of the embedded engine is worth knowing: an engine which deploys nothing
because your models did not change still reports the version it runs on, so the check runs
on every start, not only on the one which changed a model.

### Which methods a workflow of an older version reaches

Camunda 7 runs a workflow on the model it was started with, also after you deployed a newer one. Say
version 1 of a process has the expression `${checkTheOldWay}` at a task, and version 2 has
`${checkTheNewWay}` at the same task. A workflow started on version 1 still asks for
`checkTheOldWay`, and it reaches the `@WorkflowTask` method of that name. It never reaches the method
version 2 names at the same element. This holds for a task wired by `camunda:expression` or
`camunda:delegateExpression`, for a user task's form key and for a listener you modelled.

To keep serving such a workflow, keep its method and say which version it is for:

```java
@WorkflowTask(taskDefinition = "checkTheOldWay", version = "1")
public void checkTheOldWay(final Order order) {
    ...
}
```

Without the `version` attribute the start refuses the method, because it matches no task of the
model you deploy now.

If you remove the method, the start tells you which task definitions of version 1 nothing serves any
more and how many workflows still run on that version. A workflow of version 1 which reaches that
task ends in an incident. The incident names the task definition, the element and the version. A
listener without its method is evaluated by the engine itself, and its incident names the expression
the engine could not resolve. Add the method again, or fade the version out with `outfaded-versions` once its workflows are done.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#40-a-workflow-is-served-from-the-model-of-its-own-version)

VanillaBP 1 looked a task up by its element alone. Two versions with different expressions at one
element were then a matter of chance, and a workflow could run the method of the other version.
Version 2.0 decides by the version a workflow runs on.

### A process id you declare without a model

Renaming a BPMN process leaves its old id in the engine, with every version ever deployed under it
and with the workflows still running on them, and
`@WorkflowService(secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "<old id>"))` is how your
application says that it answers for both names. On Camunda 7 that declaration is enough: while a
workflow module starts processing, the adapter reads the model of every version the engine still
holds under the declared id and wires its tasks, so the workflows on it reach the `@WorkflowTask`
methods of your current application. The log of every start says which id was wired and how many
versions it found.

Reading the models is what makes this exact rather than approximate. A task wired by
`camunda:expression` completes when your handler returns, one wired by
`camunda:delegateExpression` can stay open for a `@TaskId` method, and only the model of that
version says which of the two a task is.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#13-the-workflows-of-a-renamed-process-are-served-from-the-models-the-engine-still-holds)

The engine also keeps STARTING workflows under the old id on its own: the timer of its latest
version keeps firing, and its signal subscription keeps matching a broadcast. Those starts stay
full VanillaBP workflows - `@WorkflowStartedByBpms` builds the aggregate (a signal start is told
the plain signal name, read from the engine's own copy of the model), the task after the start
event runs, and the end reaches `@WorkflowEnded`. If firing on is not what you want after the
rename, remove the timer respectively signal start from the model and deploy that under the old
id once, which is the same move the recipe below uses to end the rename.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#15-a-check-reads-the-engines-models-without-asking-who-deployed-them)

Because the engine keeps starting them, VanillaBP also judges the `@WorkflowStartedByBpms`
methods you keep for the declared id: the adapter reads the start events of every version the
engine still holds under it, and you are told when a method names a start event none of those
versions has. Nothing is deployed under that id, so nothing else could have told you, and the
method would never run while the old timer fires every night. It is a warning, never a
refused start: the models it was read from are ones nobody can change any more. A
`@WorkflowEnded` method you kept for the old id is checked in the same place, so an adapter
which cannot deliver the end of those workflows is named while the id is wired.

What such a version carries and VanillaBP cannot read costs a warning, never the start of your
application: an old version wired by `camunda:topic`, or by an expression VanillaBP does not
understand, is named together with what a workflow on it runs into, and the other versions are
wired regardless. The refusal you know from deploying such a model stays - it judges what you
can still change.

Two things stay yours while the declaration stands. A version of the old id whose tasks your
application no longer serves is reported by the check above, with the number of workflows it
affects, and a method you keep for such a version needs a `version` range which covers it. And the
engine has to still hold those definitions, which it does for as long as workflows run on them: an
operator who deletes them takes the models with them. Nothing has to be configured for any of it,
and it costs no query beyond the one the check runs anyway. The recipe for the whole rename,
including how you learn that the last workflow of the old id has ended, is
[Renaming a BPMN process](https://github.com/vanillabp/adapter-platform-integration/wiki/Renaming-a-BPMN-process).

### A suspended definition is still checked

Deleting a process definition really removes it here, so the check stops reporting about it by
itself. Suspending it does not. A suspended definition comes back the moment somebody resumes it,
its workflows never went away, and a `@WorkflowTask` method missing for one of their tasks is still
missing afterwards - so the check counts a suspended version like every other one, and no
configuration key changes that. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#12-a-suspended-process-definition-counts-and-the-only-way-past-it-is-a-system-property)

### The emergency exit `vanillabp.ignore-suspended-process-definitions`

There is one situation the rule above does not fit: your application has to be up **now**, and the
old version standing in its way is nobody's to clean up at this minute. Start it with

```
-Dvanillabp.ignore-suspended-process-definitions=true
```

or, equivalently, with the environment variable

```
VANILLABP_IGNORE_SUSPENDED_PROCESS_DEFINITIONS=true
```

and every suspended process definition drops out of the check. Where both are set the system
property wins. Only the value `true` counts - upper and lower case do not matter, and any other
value is reported and changes nothing.

Why two ways in: a Quarkus native image does evaluate `-D` arguments on its command line, but it
reads neither `JAVA_OPTS` nor `JAVA_TOOL_OPTIONS`, which is where a container usually carries them.
Without the variable the switch would do nothing at all in a native image and say nothing about it
either, and silence is the worst thing an emergency exit can do. In Kubernetes the variable also
spares you a change to the start command.

It is not a configuration property, and that is on purpose. A key in your `application.yaml` gets
committed and is then set forever without anybody noticing it again, while this switch is meant to
be the decision of one start, typed where it can be seen. The adapter reads it from neither
Spring's environment nor Quarkus' config, and it is no part of the configuration surface documented
above.

Every start it is set for writes two warnings: one saying the exit was taken and what follows from
it, one naming the versions it hid, so the list is still there for whoever cleans up later. Neither
is remembered anywhere, which means both keep coming back until the switch is gone. And the thing
it buys you time with is real: resume such a definition and its workflows walk into a task nobody
serves, which you find out about as an incident on a live workflow. Take the switch back out once
your application is up.

The name has no adapter part and no adapter id in it, because it is meant to be found in a hurry
rather than configured. An application with two Camunda 7 adapter ids cannot take the exit for one
of them alone.
