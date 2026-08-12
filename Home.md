## VanillaBP adapter for Camunda 7

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to
[Camunda 7](https://camunda.com/), the **embedded** workflow engine: it runs inside your application's JVM, on
your application's database and within your application's transaction, which is the whole point of Camunda 7.

Everything not specific to Camunda 7 (workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
migration, Spring Boot / Quarkus setup) is documented in the
**[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)**. Read that first. This wiki
only adds what is Camunda 7 specific.

### Contents

1. [Getting started](#getting-started)
1. [Configuration](Configuration) — the adapter's keys below `vanillabp.adapters.<id>.*`
1. [Workflow tasks](Workflow-tasks) — how BPMN tasks are wired to `@WorkflowTask` methods, retries, user tasks
1. [Message correlation](Message-correlation) — how messages reach a running workflow
1. [Transactional behavior](Transactional-behavior) — the in-transaction guarantee and its exceptions
1. [Viewing workflows](Viewing-workflows) — process definitions, BPMN XML and the execution history
1. [Cockpit, Tasklist and Admin](Cockpit-Tasklist-and-Admin) — Camunda's web applications at `/camunda` (Spring Boot)
1. [Modelling BPMN for Camunda 7](#modelling-bpmn-for-camunda-7)

## Getting started

### Spring Boot

One dependency; it transitively pulls in the platform-neutral adapter core and the VanillaBP Spring Boot
integration:

```xml
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-adapter-spring-boot</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
```

### Quarkus

Both VanillaBP and the adapter are Quarkus extensions, so both have to be added explicitly:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>vanillabp-quarkus-integration</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-adapter-quarkus</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
```

**JVM mode only — native images are not supported.** The engine stack (MyBatis, JUEL, scripting, reflective
delegate instantiation) is reflection-heavy; Camunda never supported native images and neither do the forks.

Camunda's web applications are not available here either: Cockpit, Tasklist and Admin are a servlet application
built on Spring, so [they run on Spring Boot only](Cockpit-Tasklist-and-Admin).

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

## Supported Camunda version

This adapter pins Camunda **7.24.x**. Camunda 7.24 is the final feature release of Camunda 7 (October 2025, LTS);
the community edition is **end-of-life**, no further community releases are expected. Migrating away from it
without touching business code is exactly what VanillaBP's
[BPMS migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) is for.

## Modelling BPMN for Camunda 7

Model with the [Camunda Modeler](https://camunda.com/download/modeler/) (Camunda 7 / *Platform* diagrams). The
BPMN elements and attributes Camunda 7 supports are documented in the
[Camunda 7 BPMN 2.0 reference](https://docs.camunda.org/manual/7.24/reference/bpmn20/).

VanillaBP narrows this down considerably, because the workflow aggregate, not process variables, is the source
of truth:

- **Tasks** are wired by expression rather than by Java delegate classes, see [Workflow tasks](Workflow-tasks).
- **Expressions** in gateway conditions, timer definitions and multi-instance collections (`${riskAcceptable}`,
  `${items}`) resolve against the workflow aggregate identified by the business key (getter → boolean getter →
  field). No process variables have to be set.
- **Messages** are correlated by the workflow aggregate's ID, see [Message correlation](Message-correlation).
- **Input/output mappings** are only needed where a `@WorkflowTask` method declares a `@TaskParam`.
