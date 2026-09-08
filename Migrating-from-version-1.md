An application which ran the version-1 Business Cockpit adapter for Camunda 7 keeps its Java code:
`@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, `@DetailsEvent`, the prefilled details objects
and `BusinessCockpitService` are what they were. What changes is the dependency, the configuration and
a handful of behaviours the cockpit shows you.

1. [The dependency](#the-dependency)<br>
   Which artifact replaces the version-1 one, and what it no longer drags along.
1. [The configuration](#the-configuration)<br>
   Where the keys moved, and what happens to one you leave behind.
1. [What the cockpit shows differently](#what-the-cockpit-shows-differently)<br>
   The behaviours you will notice in the cockpit after the upgrade.
1. [What is gone](#what-is-gone)<br>
   Settings and a database table the version-2 extension does without.

## The dependency

Version 1 was an artifact of the cockpit repository,
`io.vanillabp.businesscockpit:camunda7-spring-boot-adapter`, together with the
`io.vanillabp.businesscockpit:adapters-commons` it depended on. It is replaced by the artifact of
this repository, which comes in a variant per platform, see [Getting started](Home#getting-started).
Version 1 had no Quarkus variant at all.

The version-1 adapter depended on VanillaBP 1's `spring-boot-support`, which is why it could only run
inside a Spring Boot application and only next to VanillaBP's own Camunda 7 adapter of the same
release. This one is an extension of the VanillaBP core and depends on nothing of the sort.

## The configuration

Every key moved from `vanillabp.cockpit` to `vanillabp.extensions.business-cockpit`, and from
`vanillabp.workflow-modules.<id>.cockpit` to
`vanillabp.workflow-modules.<id>.extensions.business-cockpit`. Most of them kept their name, the
address of the cockpit server and everything else about that connection included: the timeouts, the
proxy, the truststore and the client-credentials flow are configured exactly as they were. The full
table, key by key, is on the [Configuration](Configuration) page.

Two moves are worth checking by hand. A key you wrote per workflow or per user task stood below
`vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit` and stands below `workflows` inside the
module's own extension section now, so `cockpit.template-path` of a workflow becomes
`…extensions.business-cockpit.workflows.<wf>.template-path`; the level did not disappear, it changed
places. And `rest.connect-timeout` and `rest.read-timeout` are read as a span of time now, so a
version-1 `20000` becomes `20s` or `PT20S` rather than staying a number of milliseconds.

Nothing is silently ignored: a version-1 key left in place has no effect, and the extension ends the
boot naming the version-2 key it is missing.

## What the cockpit shows differently

Every user task appears now. Version 1 reported a user task only when a `@UserTaskDetailsProvider`
matched it, and dropped the event otherwise without saying so. Now every user task of a deployed
process is reported, and a provider decides how much the cockpit shows about it rather than whether it
shows it. Expect tasks in the cockpit which were not there before; give them a provider or a template
if their BPMN name is not the title you want.
[(why)](https://github.com/vanillabp/businesscockpit-camunda7-adapter/blob/main/DECISIONS.md#2-every-user-task-is-reported-whether-or-not-the-application-enriches-it)

Nothing is lost when the cockpit server is down. Version 1 sent its reports after the transaction
committed and forgot them when the send failed. A report is now an outbox entry written in the same
transaction as the work which caused it, retried until the server takes it. What you see of that is a
report arriving later than it used to, and a burst of changes to one task arriving as one report
carrying the current state.

Event ids are stable. Version 1 built the id of an event from `System.nanoTime()`, so the same engine
event reported twice looked like two events. It is the task's id and the event's name now, so a
repetition is recognizable as one.

A user task is read when the report is sent rather than when the event happened. The assignee, the
candidates, the dates and the variables a `@TaskParam` parameter is bound from are read at that point.
A task which the engine has finished with by then is read from history, which keeps no variables, so a
details provider of such a task sees none. Its candidates come from the engine's identity-link log
where the history level is `full`, and are empty otherwise.

`@TaskParam` sees more than it did. Version 1 bound such a parameter from the variables local to the
task's execution. It is bound from every variable the task can see now, the process variables of the
enclosing scopes included, so a parameter which resolved before still resolves.

`BusinessCockpitService` is optional. Version 1 required the workflow service of a primary process to
inject it whether it used it or not. It is injected only where it is used now.

One thing your engine has to satisfy which version 1 never asked about: it has to write history.
Version 1 read a workflow's lifecycle from the Camunda Spring Boot starter's eventing, this one reads
it from the engine's history, so an engine whose history is switched off ends the boot with a message
rather than leaving the cockpit empty. Every level from `activity` upwards writes what is read, Camunda's
default `audit` among them, so an engine you never lowered is one you need not touch.

## What is gone

`user-tasks-enabled` and `workflow-list-enabled` switched the two halves of the cockpit off. An
application which wants neither leaves the extension out of its dependencies.

`group-hierarchy-bean-name` pointed at a bean which built the group hierarchy. The hierarchy is
configuration now, written under `group-hierarchy.<group>`.

`rest.log` switched a request log on. The REST client logs through SLF4J now, so the logging
configuration of your application does it: set the logger
`io.vanillabp.cockpit.bpms.api.v1_1.BpmsApi` to `DEBUG`.

The cockpit's own process-instance table is gone as well. Version 1 kept a table about the workflows it
had seen; what the cockpit needs is read from the engine when it is needed, and what has to survive a
crash is the outbox entry VanillaBP already writes.

Every key with its successor, including the ones which have none, is on the
[Configuration](Configuration) page.
