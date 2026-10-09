Your workflow aggregate shares values, and this engine has to store them. Most of them it stores as themselves, so
`${amount > 1000}` compares numbers and Cockpit shows something an operator can read. The rest becomes an object
variable, and then a serialization format decides what a model reads and what happens to the workflows already
running when you rename a class.

The four questions below are the ones every adapter wiki answers, in the same order, so you can lay two BPMS next to
each other: [Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/What-becomes-of-a-shared-value)
and the [Process-Engine-API](https://github.com/vanillabp/process-engine-api-adapter/wiki/What-becomes-of-a-shared-value).

1. [What the platform decided before the BPMS sees anything](#what-the-platform-decided-before-the-bpms-sees-anything)<br>
   The flattening every adapter is handed the result of, and the shapes which are left after it.
1. [What this BPMS stores as itself](#what-this-bpms-stores-as-itself)<br>
   The variable types this engine has, and the two kinds of value which become an object variable.
1. [What your application can say about it](#what-your-application-can-say-about-it)<br>
   The `serialization-format` property, the dataformat it needs on the classpath, and where the format you chose
   loses something anyway.
1. [What it costs to configure nothing](#what-it-costs-to-configure-nothing)<br>
   Java serialization, what it charges for a blob in Cockpit, and the cheaper way round all of it.

This page is about the way out. What a `@TaskParam` of your method reads back is the way in, and it is written down
in [What a `@TaskParam` reads here](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/README.md#what-a-taskparam-reads-here).
When the values are handed over is [What reaches the engine](Configuration#what-reaches-the-engine).

## What the platform decided before the BPMS sees anything

Sharing does not hand your objects to the engine. VanillaBP flattens what your aggregate exposes first: enums, a
`UUID` and the `java.time` values arrive as text, collections arrive as lists, and a nested object arrives as a map
of its own readable attributes. That rule is written down once, with its examples, in
[What is shared, and when](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#what-is-shared-and-when), and it reads the same for every BPMS.

What is left for Camunda 7 to decide is a number, a text, a boolean, a character, a list and a map. The rest of
this page is what it does with each of them.

## What this BPMS stores as itself

Camunda 7 stores a short, an integer, a long, a double, a boolean, a string, a date and bytes as themselves, so
`${amount > 1000}` compares numbers and Cockpit shows a value. A `Character` is written as a string, which EL
compares to `'A'` and to `"A"` alike.

Everything else becomes an object variable, and **an object variable is stored in whatever serialization format the
engine is told to use**. Two kinds of value end up there. One is a nested value, which after the flattening above is
a map or a list. The other is a number this engine has no type for: a `BigDecimal`, a `BigInteger` or a `Float`.
Those keep their class rather than being widened to a double, which is the value your code holds and the value
VanillaBP 1 gave your models [(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#16-a-number-the-engine-has-no-variable-type-for-keeps-its-class).

### What this adapter tells the startup check

Since VanillaBP 2 the platform looks at the TYPE of every value which travels, while your application starts, and refuses a value whose type may not arrive as what it was unless you declared it. The rule and the property are on [Which types may travel](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#which-types-may-travel).

The platform asks this adapter what Camunda 7 does with a type, and the answer follows the section above. A text, a boolean, an enum and the numbers the engine has a type for survive. A `BigDecimal` and a `BigInteger` are reported as changed: on the way out an expression reads whatever the configured format produced, on the way back the number arrives as the declared type but without the scale it was written with. Everything else is answered with "cannot say", because what an object variable is worth depends on a dataformat VanillaBP does not own. That answer costs a warning and never a failed start.

The same check has a second half, and that one is about the expressions in your models rather than the values which travel. Camunda 7 evaluates JUEL, so an expression is what sits between `${` and `}` or between `#{` and `}`, and the rest of an attribute is text. `R3/${firstRun}/PT${pauseHours}H` carries two expressions, and `PT1H` carries none.

The adapter reads the places where Camunda 7 lets an expression decide something quietly: the condition of a sequence flow, the condition of a conditional event, the definition of a timer, and the cardinality, the collection and the completion condition of a multi-instance element. Each one goes to the core with the element it sits in and the text JUEL evaluates, and the core says what it costs. An expression walking a path or calling a method is warned about, one which computes is noticed, and one which names a single variable is what VanillaBP recommends and is quoted nowhere. A process whose expressions are all of that last kind says nothing at all. The pattern the message asks for is [Decoupling BPMN from the data model](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#decoupling-bpmn-from-the-data-model), and `accept-expressions-in-the-model` is how you say that a process means its expressions the way they are written.

What the check reads is the model this version of your application deploys. The engine still holds the older versions, and workflows are still running on them, but those models are not read for this: a model in the engine cannot be edited any more, so a message about it would ask for work nobody can do.

## What your application can say about it

Configure a serialization format, and put a Camunda dataformat on the classpath which can provide it. The SPIN JSON
dataformat provides `application/json` and is the one to start from; the second option is
[camunda-xstream](https://github.com/RasPelikan/camunda-xstream) for `application/xstream`, which is XML. VanillaBP
applies the format to the engine (`defaultSerializationFormat`) and to the variables it writes.

The format is resolved per workflow, then per workflow module, then per adapter:

```yaml
vanillabp:
  adapters:
    camunda7:
      serialization-format: application/json
  workflow-modules:
    my-module:
      adapters:
        camunda7:
          # a workflow module may deviate
          serialization-format: application/xstream
      workflows:
        MyWorkflow:
          adapters:
            camunda7:
              # and so may a single workflow
              serialization-format: application/json
```

The workflow a format is read for is the BPMN process the values are written into. Your process service belongs
to the process you started, but a task, a waiting message or a call activity may put the values into a called
process. Then the entry of the called process counts: `workflows.ShipmentProcess` for a task of `ShipmentProcess`,
even if you call the process service of `OrderProcess`.

### Telling the engine about the dataformat

A dataformat comes as a Camunda **engine plugin**, and an engine VanillaBP builds has to be told about it. Name
the plugin's class and its properties per adapter id - Camunda applies those properties itself, with the very code
which reads the `<property>` elements of a `bpm-platform.xml`, so they are converted to the types the plugin
declares. The keys are kebab-case, as everywhere in this configuration (`allowed-types` sets `allowedTypes`), and
which of them exist is the plugin's documentation:

```yaml
vanillabp:
  adapters:
    camunda7:
      serialization-format: application/json
      engine-plugins:
        spin:                                                 # a name you choose
          plugin-class: org.camunda.spin.plugin.impl.SpinProcessEnginePlugin
```

The SPIN JSON dataformat needs no properties at all; the plugin class and the dependency on the classpath are
enough. A plugin which does take properties is configured the same way:

```yaml
vanillabp:
  adapters:
    camunda7:
      serialization-format: application/xstream
      engine-plugins:
        xstream:
          plugin-class: org.camunda.xstream.ProcessEnginePlugin
          properties:
            encoding: UTF-8
            allowed-types: my.project.**,other.project.**     # example, see below
```

Configure the plugin here rather than through whatever mechanism it brings along: this is the one place which
works the same on Spring Boot and on Quarkus, and it is **per adapter id** - which a side-by-side migration needs,
where two embedded engines each carry the plugins their models require.

`allowed-types` is not decoration. XStream refuses to deserialize types it was not told about, so an expression
reading a nested value fails until the aggregate's types are listed - full class names, type hierarchies (prefix
`<`) or wildcards, as the plugin documents.

A plugin needing more than a constructor without arguments is contributed as a bean instead: every
`ProcessEnginePlugin` bean of the application is applied to every engine this adapter builds.

```java
@Produces                                   // Quarkus; a @Bean method on Spring Boot
@Singleton
ProcessEnginePlugin somePlugin() {

  return new SomePlugin(somethingItNeeds);

}
```

### Where the format you chose loses something

A format decides what your value reads as, and it may not carry the type unchanged. JSON has one number type, so a
`BigDecimal` of `120.50` is written as `120.5` and comes back as `120.5`. One level down it loses more than a digit:
nothing in the map records what its members were, so `order.total` comes back as a `Double` and
`${order.total.scale()}` raises an incident where Java serialization answered it. A comparison is unaffected either
way, because EL coerces both sides of `${total > 100}` to `BigDecimal`, but a rendered value and a comparison for
equality are not.

You do not have to find that out in production. While your application starts, the adapter writes a sample of the
type through the engine's own serializer for the format you configured and reads it back. Where the two differ it
warns, once per attribute your models read, and names the attribute, the format and what the engine answered:

```
Camunda7[c7]: BPMN process 'LoanApproval' of workflow module 'loans' shares 'total' as a java.math.BigDecimal, and
the serialization format 'application/json' configured for it cannot carry that type without loss: the engine reads
a value of 120.50 back as 120.5. ...
```

It measures rather than reading from a list of types, because the dataformat is yours: register a JSON dataformat
which keeps the scale and the warning disappears.

## What it costs to configure nothing

Without a format the engine falls back to its own default, Java serialization, and that is a bad place to end up
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#9-a-nested-shared-value-travels-in-the-engines-own-serialization-format):

- Cockpit shows a base64 blob instead of the data, so nobody operating the workflows can read what a decision was
  made on;
- the engine's database then holds serialized instances of YOUR classes. Rename an attribute, move a class, change
  a `serialVersionUID` and the running workflows carry values the new code cannot read any more;
- an expression navigating the value (`${order.customer.name}`) only works while the class in the database and the
  class on the classpath still match.

The adapter warns once when it writes such a value while no format is configured. The round-trip check of the
previous section stays silent then, since Java serialization carries every one of these types exactly - what that
costs you is the blob above.

The cheapest way past all of this is to share less. A workflow aggregate shares the results a model decides on and
the values an operator reads, not everything a business object happens to hold, and an attribute your models never
read is one `@NoSyncWithBPMS` away from being nobody's problem.
