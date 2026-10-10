## VanillaBP adapter for Camunda 7

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to
[Camunda 7](https://camunda.com/), the **embedded** workflow engine: it runs inside your application's JVM and on
your application's database. Tasks are delivered to your code inside the engine's own transaction, unless you give
the engine a datasource of its own; operations which progress a workflow run right after your transaction
committed, so they can be repeated when they lose a concurrency conflict — see
[Transactional behavior](Transactional-behavior).

Everything not specific to Camunda 7 (workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
migration, Spring Boot / Quarkus setup) is documented in the
**[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)**. Read that first. This wiki
only adds what a user of THIS adapter has to know:

1. [Getting started](#getting-started)<br>
   The one dependency per platform, and the smallest configuration which runs.
1. [Transactional behavior](Transactional-behavior)<br>
   Which operations run after your transaction committed, and what still answers inside it.
1. [Configuration](Configuration)<br>
   The adapter's keys, what your BPMN model has to look like and what reaches the engine.
1. [What becomes of a shared value](What-becomes-of-a-shared-value)<br>
   What this engine stores as itself, the serialization format the rest needs, and what it costs to configure none.
1. [Cockpit, Tasklist and Admin](Cockpit-Tasklist-and-Admin)<br>
   Camunda's web applications at `/camunda`, on Spring Boot.
1. [Deviations](Deviations)<br>
   Where this adapter does not deliver what VanillaBP promises.
1. [What the adapter changes in the BPMN it deploys](#what-the-adapter-changes-in-the-bpmn-it-deploys)<br>
   The listeners, the rewritten identifiers, the transaction boundaries and the business key a call activity passes on.
1. [Supported Camunda version](#supported-camunda-version)<br>
   Which Camunda 7 this adapter pins, and what its end-of-life means for you.
1. [Extending the adapter](Extending-the-adapter)<br>
   For an extension running inside the engine: where its hooks go and what the adapter answers.

**Coming from VanillaBP 1?** The keys of the version-1 Camunda 7 adapter and what they became are in the platform
wiki, key by key, together with the behaviours which changed underneath:
[Migrating from VanillaBP 1 to 2](https://github.com/vanillabp/adapter-platform-integration/wiki/Migrating-from-version-1). This wiki describes version 2 and does not repeat the mapping.

## Getting started

### Spring Boot

One dependency; it transitively pulls in the platform-neutral adapter core and the VanillaBP Spring Boot
integration:

```xml
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-adapter-spring-boot</artifactId>
  <version>2.0.0</version>
</dependency>
```

### Quarkus

Both VanillaBP and the adapter are Quarkus extensions, so both have to be added explicitly:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>vanillabp-quarkus-integration</artifactId>
  <version>2.0.0</version>
</dependency>
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-adapter-quarkus</artifactId>
  <version>2.0.0</version>
</dependency>
```

On Quarkus the adapter runs in JVM mode and without Camunda's web applications, see [Deviations](Deviations).

### Minimal configuration

The adapter provides the VanillaBP adapter *type* `camunda7`. If Camunda 7 is the only BPMS of your application,
**adding the dependency is the configuration**: no `vanillabp.*` property at all. The adapter is derived from the
classpath (its id is the type `camunda7`), your workflow modules are found by their descriptors and their BPMN is
read from the [conventional location](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#where-vanillabp-looks-for-bpmn-files)
`classpath*:<workflow-module-id>/processes/camunda7`.

The engine runs on the application's datasource, so nothing has to be pointed at a database either, unless the
application provides SEVERAL datasources, see [Configuration](Configuration#choosing-the-datasource).

Everything you may still want to configure lives in the adapter's own section:

```yaml
vanillabp:
  adapters:
    camunda7:
      history-time-to-live: P30D
```

Give the adapter instance a **custom id** whenever the id is not the type, e.g. to run two Camunda 7 engines side
by side. Then the type and the priority list are required:

```yaml
vanillabp:
  prioritized-adapters:
    - c7
  adapters:
    c7:
      type: camunda7
```

That is all: the embedded engine is built on the application's `DataSource` and transaction manager, its schema is
created on boot and the BPMN files of every workflow module are deployed. All further keys are optional and
documented on the [Configuration](Configuration) page.

A `DataSource` and a transaction manager must be present: a Camunda 7 application always needs a database.

## What the adapter changes in the BPMN it deploys

The BPMN files you write are not what the engine gets: the adapter prepares them while deploying. Nothing of this
changes the model in your repository. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#5-the-adapter-changes-the-bpmn-it-deploys-and-only-in-ways-the-models-author-can-predict)

- **Listeners** are attached where VanillaBP needs to hear from the engine (task lifecycle, every start event of a
  process, the end of a workflow). A called process, declared in `secondaryBpmnProcesses`, gets no end listener, and
  the listener on its start event only hands the caller's name on: a called process is a step of its caller's
  workflow, so its start and its end are not reported.
- **Identifiers are rewritten** when name-clash avoidance is set to `use-prefix` — process ids, message, signal, error
  and escalation names, the `calledElement` of a call activity so it still addresses the renamed process, and decision
  ids together with the `decisionRef` of a business rule task so it still finds the renamed decision, also where the
  `decisionRef` is an expression (see [Configuration](Configuration)).
  [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#33-a-decision-named-by-an-expression-gets-the-prefix-in-front-of-the-expression)
- **Transaction boundaries are set** while the engine parses the model, so the deployed XML does not show them. A
  service, send, business rule and script task gets `asyncBefore` and `asyncAfter`, so each one runs in a job and a
  transaction of its own. A user task and a receive task get `asyncAfter` only, and the `asyncBefore` of a user task is
  switched off. A flag you set yourself on these elements is replaced. The engine ignores the flags on a compensation
  handler, so all handlers of one compensation run in one transaction, and the deployment warns about it.
  [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#35-a-compensation-runs-in-one-transaction-and-the-deployment-says-so)
- **A call activity passes the business key** on to the called process, where both processes work on the same
  [workflow aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates). Camunda 7
  does not do that on its own, and the business key is where this adapter keeps the aggregate's id — without it the
  first task of the called process cannot find the aggregate. A call activity addressing a process by an expression
  gets no answer written onto it, because the model does not say which process will be called; the called process is
  asked about while it runs instead, so the caller's name still reaches it where both work on one aggregate
  (see decision 32). A called process with an aggregate of its own keeps its own identity, and a
  `camunda:in businessKey` you modelled yourself always wins.
- **A call activity says whether it continues the caller's business case**, as a `camunda:property` named
  `vanillabp:sameWorkflowAggregate`, written wherever the business key is passed on. It is what tells a running
  workflow how far the multi-instance context of a caller reaches, see
  [The iteration a called process runs in](Configuration#the-iteration-a-called-process-runs-in).

All of this, and the transaction boundaries of [Transactional behavior](Transactional-behavior), applies to a process
one of your `@WorkflowService` classes claims. A process which only sits in your file, and which you marked with
`vanillabp.workflow-modules.<module>.workflows.<process>.implemented-externally: true`, is deployed as you modelled
it, apart from the renamed identifiers of `use-prefix`. A process somebody else deployed into the same engine is not
touched at all, its `asyncBefore` and `asyncAfter` included
([a process nobody claims](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-somebody-else-serves)).

## Supported Camunda version

This adapter pins Camunda **7.24.x**. Camunda 7.24 is the final feature release of Camunda 7 (October 2025, LTS);
the community edition is **end-of-life**, no further community releases are expected. Migrating away from it
without touching business code is exactly what VanillaBP's
[BPMS migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) is for.
