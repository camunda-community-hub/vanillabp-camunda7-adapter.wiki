Most applications never read this page. It is for somebody writing an EXTENSION of this adapter: a
VanillaBP extension which runs inside the engine this adapter built, the
[VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit) being the one it was
written for. If you are using the adapter rather than extending it,
[Configuration](Configuration) is the page you want.

Camunda 7 runs embedded, which is the whole reason this page exists. An extension of this adapter
runs in the same JVM, on the same execution tree and against the same process definitions, so
every fact it needs is a fact the adapter already looked up. Reading the engine's internals a
second time works right up to the next engine release.

1. [Hooks inside the engine](#hooks-inside-the-engine)<br>
   Where a parse listener and a history event handler go.
1. [What the adapter answers](#what-the-adapter-answers)<br>
   The facts it already looked up, per configured adapter id.
1. [Whose transaction you are in](#whose-transaction-you-are-in)<br>
   The one answer which used to be given twice, differently.

## Hooks inside the engine

VanillaBP builds the plain Camunda engine itself, so Camunda's Spring Boot starter and its engine
plugins are not there. `Camunda7EngineCustomizer` (package `io.vanillabp.camunda7.engine`) is where
an extension puts what it would have put into a plugin. On Spring Boot it is a bean of that type,
on Quarkus a CDI bean.

|              Method               |                            What it contributes                            |
|-----------------------------------|---------------------------------------------------------------------------|
| `parseListenersBefore(adapterId)` | parse listeners running before VanillaBP's own, so a model is seen untouched |
| `parseListenersAfter(adapterId)`  | parse listeners running after VanillaBP's own, which is the usual case     |
| `historyEventHandler(adapterId)`  | a handler for the engine's history events, installed next to the engine's own |
| `customize(adapterId, config)`    | the engine configuration itself, for what the three above do not cover     |

Every method has a default, so contribute what you need and nothing else. A customizer is asked
once per configured `camunda7` adapter id, with that id in hand, because two ids are two engines.

A built-in task listener attached by a parse listener contributed "after" runs after the ones
VanillaBP attaches, which is the order an extension tracking user tasks needs. The history event
handler is installed as a composite next to the engine's own, so the history level and everything
else about history stay as configured.

## What the adapter answers

The package `io.vanillabp.camunda7.api` carries the facts this adapter already looked up. It is
API of the adapter, not of the VanillaBP adapter SPI: none of it is a mechanism another BPMS
shares.

|                     Entry point                     |                              What it answers                              |
|-----------------------------------------------------|---------------------------------------------------------------------------|
| `Camunda7MultiInstances.of(...)`                    | the multi-instance scopes an execution runs in, outermost first and across the call activities of one workflow aggregate |
| `Camunda7TaskDefinitions.of(formKey, elementId)`    | what a user task is called: the form key, the element id where there is none |
| `Camunda7TaskDefinitions.formKeyOf(...)`            | the form key as the modeller wrote it                                      |
| `Camunda7Executions.rootProcessInstanceIdOf(...)`   | the root of a workflow, an instance nobody called being its own root       |
| `Camunda7EngineFacts`                               | the tenant, the transaction answer, the task registry and the deployed version |

`Camunda7EngineFacts` exists once per configured `camunda7` adapter id, on both platforms. On
Spring Boot it is a bean named `Camunda7_EngineFacts_<id>`; on Quarkus it is an entry of the
produced `List<Camunda7EngineFacts>`, and `adapterId()` tells two engines apart.

Through it you reach two lookups worth knowing about. `taskRegistry().resolve(tenantId,
processDefinitionKey)` is the way back from what the engine reports to the workflow module and the
plain BPMN process id. It is a lookup, never a string somebody cuts a prefix off, and it fills up
while the deployment pipeline runs: complete for a workflow module once VanillaBP wired it, and
complete for the application once the pipeline finished. An empty answer means this application
deployed no such process, which is a normal thing on a database another application shares.
`definitionOf(processDefinitionId)` answers the deployed version out of the cache a running
workflow already paid for, and `displayVersion()` on the result is how an operator reads it, the
same way for every BPMS.

One rule is easy to get wrong. A form key which is an expression resolves to its own text,
`${formOf(task)}` staying `${formOf(task)}`, never to the value the engine computes from it. The
computed value differs per workflow instance, so a task would otherwise reach you under as many
identities as it has instances, and the same task would look different while a model is parsed
and while a workflow runs on it. `Camunda7TaskDefinitions.formKeyOf(...)` reads the written text
from a model, from a parsed task definition and from a definition the engine holds, so all three
readings give you one string.

## Whose transaction you are in

`Camunda7EngineFacts.joinsTheApplicationTransaction()` answers it, and it is the adapter's own
answer rather than a property you read yourself.

It is `true` while the engine runs on the application's data source, which is the normal case and
the reason an embedded engine is chosen. Something your extension writes then belongs in the
caller's transaction: it happens if and only if the work which caused it was committed.

It is `false` once the adapter id was given a data source of its own through
`vanillabp.adapters.<id>.data-source-name`. The engine then writes to a resource the application's
persistence does not take part in, so the two commit separately and your write needs a transaction
of its own. That holds on Quarkus as well, where the engine is built on the container's
transaction manager: a JTA transaction around two independent data sources is still two commits.
It is the same answer which makes such an adapter id deliver repeatable tasks and name its
deliveries, see [Transactional behavior](Transactional-behavior).
