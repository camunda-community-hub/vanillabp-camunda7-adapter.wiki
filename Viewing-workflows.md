How this adapter serves VanillaBP's [viewing API](https://github.com/vanillabp/adapter-platform-integration/wiki/Viewing-workflows)
(`getProcessDefinitions`, `getBpmnXml`, `getWorkflowHistory`).

## Where the data comes from

Camunda 7 runs embedded and is authoritative for everything the viewer needs — both sources are cheap local
queries in the application's own database:

| Data | Camunda 7 source |
|------|------------------|
| Process definitions, versions, BPMN XML | `RepositoryService` (every deployed version) |
| Workflow start/end, element history, errors | `HistoryService` (instance timeline, incidents) |

There is neither an eventual-consistency lag nor a "deployed by a previous application version" limitation:
definitions of older deployments stay resolvable as long as they are deployed in the engine.

## Addressing

- The workflow is found by its **business key** (the workflow aggregate's ID) and — in the default
  [name-clash-avoidance mode](Configuration#keeping-workflow-modules-apart) — the **tenant id** (the workflow
  module). Without a tenant the prefixed process definition key identifies the module instead.
- The **history context** of a call activity is the called instance's process instance ID. A context belonging to
  a different workflow is rejected (and logged) — you cannot read a foreign workflow's history through it.
- The **process definition id** inside VanillaBP's opaque id is Camunda's own process definition id
  (`MyProcess:1:8a9c…`), so the exact version an instance runs on is served, not merely the latest one.

## Element history

`HistoricActivityInstance` records **activities** (tasks, gateways, events, call activities, sub processes,
multi-instance bodies) in execution order — not sequence flows. Camunda's fine-grained activity types
(`messageEndEvent`, `boundaryTimer`, `intermediateMessageCatch`, …) are mapped onto the SPI's `WorkflowElementType`
categories; anything unknown becomes `UNKNOWN`. `isCanceled` reflects Camunda's canceled flag, and the `error`
attribute carries the message of an **open incident** of that activity.

## History configuration

- The engine's history level applies. With the default (`full`/`audit`) everything above is available; with history
  level `none` the element history is not recorded — VanillaBP then reports the definition the workflow runs on and
  a `null` element history (the SPI's "not supported by the underlying BPMS"), which is honest rather than an error.
- Cleaning up history (`vanillabp.adapters.<id>.history-time-to-live`, see [Configuration](Configuration)) removes
  ended workflows after the configured period. Afterwards an ended workflow is indistinguishable from one which
  never existed: the viewing API raises the guiding `WorkflowNotFoundException`.

## Ended workflows

Ended workflows stay viewable as long as their history exists — the adapter reports them as *completed* to
VanillaBP's BPMS election, which is also what makes operations on ended workflows (e.g. correlating a message) a
warned no-op instead of an error.

## BPMN XML

The XML returned is the model **as deployed by VanillaBP**. It is semantically the BPMN file of your workflow
module, serialized by the engine — attribute order and defaults may differ from your file on disk, which is
irrelevant for viewers.
