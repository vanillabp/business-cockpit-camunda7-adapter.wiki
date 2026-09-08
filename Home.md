## VanillaBP Business Cockpit adapter for Camunda 7

This adapter is what lets the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit)
show the user tasks and the business cases of an application whose workflows run on
[Camunda 7](https://docs.camunda.org/). It is an **extension** of [VanillaBP](https://www.vanillabp.io)
Version 2, not a BPMS adapter: the engine belongs to the
[VanillaBP Camunda 7 adapter](https://github.com/vanillabp/camunda7-adapter), and what this artifact adds
is a pair of ears. It listens to the embedded engine, asks your application what a task or a case is
about, and hands the result to the cockpit server.

Everything which is the same whichever engine you run on belongs to the cockpit itself: the transports
to the cockpit server, the `@UserTaskDetailsProvider` and `@WorkflowDetailsProvider` methods, the
templates the titles are rendered from. All of it is documented in the
[Business Cockpit wiki](https://github.com/vanillabp/business-cockpit/wiki). Read that first. This wiki
adds what a user of the Camunda 7 half has to know:

1. [Getting started](#getting-started)<br>
   The one dependency per platform, and what has to be there already.
1. [Configuration](Configuration)<br>
   Every key the cockpit reads, and the version-1 key it replaces.
1. [What the extension does to your engine](#what-the-extension-does-to-your-engine)<br>
   The listeners it installs, why they are built-in, and what it reads back later.
1. [Migrating from Version 1](Migrating-from-version-1)<br>
   What changes for an application which ran the version-1 cockpit adapter.

## Getting started

Your application already runs on VanillaBP 2 with the Camunda 7 adapter and already has an outbox store,
which on Camunda 7 means a relational database, the same one the engine runs on. Everything the cockpit
observes is written into that store first and sent afterwards, so nothing is reported for a workflow
which was rolled back and nothing is lost when the cockpit server is down.

### Spring Boot

One dependency; it pulls in the platform-neutral half of the cockpit extension:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda7-adapter-spring-boot</artifactId>
  <version>0.9.0-SNAPSHOT</version>
</dependency>
```

### Quarkus

Both halves are Quarkus extensions, so both are added explicitly:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>extensions-commons-quarkus</artifactId>
  <version>0.4.1-SNAPSHOT</version>
</dependency>
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda7-adapter-quarkus</artifactId>
  <version>0.9.0-SNAPSHOT</version>
</dependency>
```

### The smallest configuration which works

Where the cockpit server is, and what the cockpit has to know about your workflow module:

```yaml
vanillabp:
  extensions:
    business-cockpit:
      rest:
        base-url: http://localhost:8080
  workflow-modules:
    taxi-ride:
      extensions:
        business-cockpit:
          workflow-module-uri: http://localhost:8081/taxi-ride
          ui-uri-type: WEBPACK_MF_REACT
          ui-uri-path: /remoteEntry.js
          i18n-languages: en, de
          bpmn-description-language: en
```

Every key is described on the [Configuration](Configuration) page, and a gap in this section ends the
boot with a message naming the key which fills it.

**Nothing is configured per adapter id.** The Camunda 7 half reads the engine's own settings out of
`vanillabp.adapters.<id>.*`, which the Camunda 7 adapter already owns, and adds no key of its own. Two
configured Camunda 7 adapter ids are two engines, and both are observed: what the cockpit is told carries
the id of the engine the workflow runs on, which is what keeps a migration between two engines apart.

## What the extension does to your engine

### The listeners it installs

Your BPMN files are not touched, and neither is the model the engine deploys. On an embedded engine a
listener is not written into a model but attached while the engine parses it, which is what this
extension does: to **every user task** of every process of a workflow module it adds a listener for
`create`, `update`, `complete` and `delete`.

They are added as what Camunda calls **built-in** listeners rather than as listeners of the model, and
that is deliberate. An operator who reassigns or deletes a task from a task list or from the Camunda web
application asks the engine to skip the custom listeners, because those belong to the process and the
operator is stepping outside it. The cockpit is not part of the process, it is the window onto it, so it
still has to hear what happened. A task list showing an assignee nobody can correct is worse than no
task list.
[(why)](https://github.com/vanillabp/businesscockpit-camunda7-adapter/blob/main/DECISIONS.md#1-the-cockpits-task-listeners-are-built-in-and-they-are-added-after-vanillabps)

The listeners run **behind** the ones VanillaBP attached itself. That matters when a task is completed:
VanillaBP's own listener runs your `@WorkflowTask` method first, and the details provider the cockpit
invokes afterwards is meant to see the workflow aggregate that method changed.

Because the listeners sit on every user task, **every user task appears in the cockpit**, whether or not
you wrote a `@UserTaskDetailsProvider` for it. A provider decides how much the cockpit shows about a
task, never whether it shows it at all.
[(why)](https://github.com/vanillabp/businesscockpit-camunda7-adapter/blob/main/DECISIONS.md#2-every-user-task-is-reported-whether-or-not-the-application-enriches-it)

### How it learns about workflows

Started, completed and cancelled workflows come from the engine's own **history events**, through a
handler installed next to the engine's, so history is written exactly as before. No execution listener is
added to any model for this, and a workflow whose end nobody modelled is still reported: a workflow
terminated from the outside never reaches an end event, and Camunda records that as an end carrying a
delete reason, which is what the cockpit shows as cancelled.
[(why)](https://github.com/vanillabp/businesscockpit-camunda7-adapter/blob/main/DECISIONS.md#3-a-workflows-lifecycle-is-read-from-the-engines-history-and-only-for-root-instances)

Only root process instances are reported. A called process is a step of a business case rather than a
case of its own.

### What runs when

A listener is cheap on purpose. It writes one entry and returns, so the engine's transaction is not held
open while a server is asked anything:

```mermaid
sequenceDiagram
    participant E as Camunda 7 engine
    participant L as Cockpit listener
    participant O as Outbox
    participant D as Outbox dispatcher
    participant A as Your details provider
    participant C as Cockpit server
    E->>L: user task created (engine transaction)
    L->>O: one entry, same transaction
    E-->>O: commit
    D->>E: what is this task now?
    D->>A: enrich it
    A-->>D: details, aggregate saved
    D->>C: report
```

Everything the cockpit shows is read **when the entry is dispatched**, which is after the engine's
transaction committed: the assignee, the candidates from the task's identity links, the due and follow-up
dates, the BPMN names, the process version and the variables a `@TaskParam` parameter is bound from. A
report therefore carries the current state rather than a state which was true when the event happened,
and repeated changes of one task collapse into one report.

A task which the engine has finished with in the meantime is read from history instead of being dropped;
what history does not keep, the candidates and the variables, is then missing, and the rest is
reported.

### Transactions

The entry is written in the transaction the engine is in, so the cockpit hears about a task if and only
if the workflow which created it was committed. An engine configured with
`vanillabp.adapters.<id>.data-source-name` commits on its own and has no such transaction to share; the
entry then gets one of its own, and the two commit separately.
[(why)](https://github.com/vanillabp/businesscockpit-camunda7-adapter/blob/main/DECISIONS.md#5-the-outbox-entry-is-written-in-the-engines-transaction-unless-the-engine-has-its-own)

## Supported Camunda version

This extension reaches into engine internals, a parse listener and a history event handler, so it is
built against the same Camunda **7.24.x** the VanillaBP Camunda 7 adapter pins.
