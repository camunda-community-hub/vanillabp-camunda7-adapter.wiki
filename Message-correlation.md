# Message correlation on Camunda 7

The API and its rules (aggregate = source of truth, no payload travels to the BPMS, call within a transaction) are
described in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation). This page
adds what Camunda 7 does with it.

## Mechanism

`ProcessService#correlateMessage(aggregate, messageName)` uses the engine's message-correlation API with

- **tenant** = the workflow module ID where the
  [name-clash-avoidance mode](Configuration#keeping-workflow-modules-apart) is `by-adapter`; with `use-prefix` there
  is no tenant and the **message name** carries the workflow module as prefix instead, transparently (you always pass
  the plain name), and with `none`, the default, neither applies, and
- **business key** = the workflow aggregate's ID.

Nothing has to be modelled for this: a plain BPMN message catch event (intermediate catch event, message boundary
event, receive task) carrying the message name is enough, and **no variables are ever set**.

Because the engine is embedded, the correlation runs **entirely within the caller's transaction**: a rollback
leaves the instance waiting, exactly as if nothing had happened. Adapter ids on their own datasource run the
correlation two-phase through the outbox instead (with a waiting-subscription pre-check tolerating stale entries),
see [Transactional behavior](Transactional-behavior).

## Correlation ids

`correlateMessage(aggregate, messageName, correlationId)` disambiguates between several waiting occurrences of the
same message within one workflow. Camunda 7 matches it via the **Version-1 local-variable convention**: the
receiving scope carries a LOCAL variable named

```
<primary bpmnProcessId>-<messageName>
```

holding the expected correlation id. Only executions whose variable matches receive the message. Set that variable
in the model at the scope which waits for the message (typically the multi-instance body creating one catch event
per element).

## Starting a workflow by message

`startWorkflowByMessage(aggregate, messageName)` uses the engine's `correlateStartMessage()` against the BPMN
message start event, with the aggregate's ID as the business key and the workflow module as tenant respectively as
the message name's prefix.

## Idempotency

Correlating within the caller's transaction is not subject to the at-least-once semantics of remote BPMS: the
correlation happens once, together with your commit. The generic rule (no deduplication without a correlation id)
still applies on the *business* level: the same message may legitimately arrive several times over a workflow's
lifetime.
