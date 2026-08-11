# Configuration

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
      # OPTIONAL: prefix of the engine's database tables - lets two ids share ONE
      # datasource while running separate engines
      table-prefix: NEW_
```

| Key | Default | Description |
|---|---|---|
| `type` | the adapter id | must be `camunda7`; may be omitted if the adapter id already IS `camunda7` |
| `database-schema-update` | `true` | create/upgrade the engine schema (`ACT_*` tables) on boot; engine values apply (`true`, `false`, `create-drop`, …). Disable it if the schema is managed manually (e.g. Flyway/Liquibase) |
| `history-time-to-live` | `P180D` | engine-wide default history TTL. Camunda 7.24 rejects deployments of processes without one; a process may still override it via `camunda:historyTimeToLive` |
| `data-source-name` | — | name of an application-provided datasource this engine runs on. Required when the application provides several datasources, and one of the two ways to keep several adapter ids distinct. Read the caveats below |
| `accept-unscoped-identifiers` | `false` | states that your identifiers are unique across all workflow modules, which silences the WARN logged while the mode `none` applies (this adapter's default mode) |
| `tenant-id` | — | names the Camunda tenant used by the name-clash-avoidance mode `by-adapter` (default: the workflow module id, the version-1 behavior). Configuring it while no level uses `by-adapter` fails the boot, because the deployment would ignore the name |
| `table-prefix` | — | prefix of the engine's database tables (engine setting `databaseTablePrefix`), e.g. `NEW_` or a schema prefix `MYSCHEMA.`. Lets two adapter ids share ONE datasource while running separate engines. The tables of each prefix have to exist: `database-schema-update` creates them, but a schema named in the prefix has to exist beforehand |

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

`default` keeps the embedded-engine guarantee (engine commands join the caller's transaction). Any other name is a
separate datasource, see the caveat below.

## Several engines side by side

The same type may be configured under several ids (e.g. an old and a new Camunda 7 engine during a migration), and
**each id gets its OWN embedded engine**, named `vanillabp-camunda7-<id>`. Two embedded engines must never share
one database *and* table prefix (they would be the same engine state), so the ids have to be **distinguishable**:

- an own datasource per id (`data-source-name`), or
- one datasource and an own `table-prefix` per id, which is the migration setup on a single database.

Ids which cannot be told apart fail the boot with a guiding message naming both remedies (the check runs through
VanillaBP's adapter SPI, so every BPMS adapter is held to the same rule).

Setting up datasources is the application's concern on purpose: **VanillaBP never builds its own pool**. The
key `data-source-name` is identical on both platforms, only what it references differs:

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
      type: camunda7     # runs on the default datasource (in-transaction guarantee)
    c7-legacy:
      type: camunda7
      data-source-name: legacy   # runs on its own schema
```

An unknown `data-source-name` and two adapter ids sharing one datasource fail the boot with guiding messages.

**Caveat:** an engine on its own datasource cannot join the caller's transaction, see
[Transactional behavior](Transactional-behavior).

## Engine wiring

The engine is built by the adapter itself, not by `camunda-bpm-spring-boot-starter` (which is incompatible with
the Spring Boot 4.1 baseline VanillaBP Version 2 builds on) and not by Camunda's Quarkus extension (version-locked
to older Quarkus releases). Per configured adapter id the engine:

- uses the application's `DataSource` and transaction manager (Spring Boot: `PlatformTransactionManager`; Quarkus:
  Agroal plus Narayana JTA), so engine commands join the caller's transaction, unless `data-source-name` points
  it at its own datasource,
- creates/upgrades its schema on boot (`database-schema-update`),
- applies the default history time-to-live (`history-time-to-live`), and
- runs asynchronous continuations on a dedicated job executor thread pool (thread names contain the adapter id),
  activated only while workflow processing is started: it starts after the application is ready and stops on
  graceful shutdown, before the engine closes.

## BPMN deployment

On boot the adapter reads every executable BPMN process (`<bpmn:process isExecutable="true">`; a file may contain
several) below each workflow module's configured `resources-location` and deploys them as a single Camunda
deployment per module. Duplicate filtering is enabled, so unchanged models are not redeployed on every boot.

## Keeping workflow modules apart

How the modules are kept apart is decided by the
[name-clash-avoidance mode](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided):

| Mode | Deployment |
|---|---|
| `by-adapter` | the **workflow module ID becomes the Camunda tenant ID**, the version-1 behavior; `tenant-id` overrides the name |
| `use-prefix` | deployed **without a tenant**; instead the adapter prefixes process ids, call-activity references (`camunda:calledElement`), message names, signal names, escalation codes and error codes with the workflow module id |
| `none` (this adapter's default) | deployed without a tenant and without prefixes, so your identifiers have to be unique across modules |

The engine is multi-tenant out of the box, yet `none` is the default: keeping modules apart is possible in three
ways here - a tenant, prefixed identifiers, or an engine of its own per module (`data-source-name` for a separate
database, `table-prefix` for separate tables in a shared one) - and which one an application wants is not something
to presume. While `none` applies, the adapter logs a WARN per workflow module naming exactly these options.
**Upgrading from version 1?** Set `by-adapter`, otherwise the deployment lands in no tenant while your running
workflows live in theirs.

If the identifiers really are unique - the usual case for a single workflow module - say so once and the warning is
gone (a DEBUG line remains):

```yaml
vanillabp:
  adapters:
    camunda7:
      accept-unscoped-identifiers: true   # yes: unique across all workflow modules
```

This is an acknowledgement, not a log-level setting: with a wrong one, two workflow modules address the very same
process definitions and tasks and nothing says so any more.

### What the engine says about a tenant

Nothing, and that is worth knowing: Camunda 7 treats a tenant id as an **attribute** of the deployment and of the
process definitions, instances and tasks below it. Any name is accepted, no tenant has to exist, and none is created.

Registered tenants (`ACT_ID_TENANT`, written by `IdentityService#newTenant`) exist for tenant memberships and the
authorizations built on them, and most applications have none. If yours registers tenants but not the one VanillaBP
deploys into, the adapter WARNs: the deployment works, but nobody is authorized for those workflows. Applications
without registered tenants never see that warning.

**Task definitions are NOT prefixed by this adapter**, on purpose: a Camunda 7 task definition is the expression
text of the task (`camunda:expression`/`camunda:delegateExpression`) respectively the `camunda:formKey`, and it is
resolved WITHIN the process by VanillaBP's EL resolver. Nothing subscribes to it engine-wide, so there is nothing to
clash with. (Camunda 8 job types are the opposite case and are prefixed there.)

Without a tenant the engine cannot answer which workflow module a running instance belongs to. The adapter therefore
resolves it from the process definition key it registered while wiring, which keeps everything working that depends
on it, including the live evaluation of workflow-aggregate attributes in BPMN expressions.
