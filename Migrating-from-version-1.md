An application which ran the version-1 Business Cockpit adapter for Camunda 7 keeps its Java code:
`@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, `@DetailsEvent`, the prefilled details objects
and `BusinessCockpitService` are what they were. What changes is the dependency, the configuration and
a handful of behaviours the cockpit shows you.

1. [The dependency](#the-dependency)<br>
   Which artifact replaces the version-1 one, and what it no longer drags along.
1. [The configuration](#the-configuration)<br>
   Why it stays as it is, the one key you have to add, and what happens to a key which is gone.
1. [What the cockpit shows differently](#what-the-cockpit-shows-differently)<br>
   The behaviours you will notice in the cockpit after the upgrade.
1. [What is gone](#what-is-gone)<br>
   Two settings and a database table the version-2 adapter does without.

## The dependency

Version 1 was an artifact of the cockpit repository,
`io.vanillabp.businesscockpit:camunda7-spring-boot-adapter`, together with the
`io.vanillabp.businesscockpit:adapters-commons` it depended on. It is replaced by the artifact of
this repository, which comes in a variant per platform, see [Getting started](Home#getting-started).
Version 1 had no Quarkus variant at all.

The version-1 adapter depended on VanillaBP 1's `spring-boot-support`. It could therefore only run
inside a Spring Boot application, and only next to VanillaBP's own Camunda 7 adapter of the same
release. This one plugs into the VanillaBP core and depends on nothing of the sort.

## The configuration

Your configuration stays where it is. The keys are the ones version 1 read, in the places version 1
read them: `vanillabp.cockpit` for the whole application, `vanillabp.workflow-modules.<workflow-module-id>.cockpit`
for a workflow module, and `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.cockpit` with its
`user-tasks.<task-definition>.cockpit` for the two levels below it. A list stays a list and the group hierarchy
stays a map of lists. What a key means is on the [Configuration](Configuration) page, and what went
and why is in the last section of it.

Three things are worth checking by hand. The first is a key which is gone, `rest.log` and
`rest.retry.*` among them. Left standing on Spring Boot it does nothing. On Quarkus it ends the
build with a message naming it, because that platform refuses a key below `vanillabp` which nothing
reads. The second is a workflow module which writes some of its keys and leaves the rest out. That
ends the boot with a message naming every gap of the application, so a half-finished section is
found on the first boot rather than in production.

The third is the one key version 1 did not have and version 2 asks for. An application which
reports to the cockpit and does not write `initiator-source` does not start any more. So add this
key before you try the upgrade. Version 1 reported an empty initiator wherever nothing
set one. Version 2 asks who answers for it, because nobody can work out later who caused a case.
Write `by-application` where your details providers set the initiator themselves, which is the
usual case, and `system` where a module knows no action a user causes. The
[Configuration](Configuration) page says where the key stands and what each value does.

## What the cockpit shows differently

Every user task appears now. Version 1 reported a user task only when a `@UserTaskDetailsProvider`
matched it, and dropped the event otherwise without saying so. Now every user task of a process a
`@WorkflowService` claims is reported. A provider decides how much the cockpit shows about the task,
not whether it shows it. Expect tasks in the cockpit which were not there before. Give them a provider or a
template if their BPMN name is not the title you want.
[(why)](https://github.com/vanillabp/business-cockpit-camunda7-adapter/blob/main/DECISIONS.md#2-every-user-task-is-reported-whether-or-not-the-application-enriches-it---a-provider-still-serves-nothing-see-decision-13-and-only-a-claimed-process-counts-see-decision-14)

A provider is still not a method for the task. Version 1 asked every user task for a `@WorkflowTask`
method, and so does version 2. What is new is a way out: a task people work off in a task list gets
the line `implemented-externally: true` instead, as shown under
[what this adapter does to your engine](Home#what-this-adapter-does-to-your-engine).

Nothing is lost when the cockpit server is down. Version 1 sent its reports after the transaction
committed, and forgot them when the send failed. A report is now an outbox entry, written in the same
transaction as the work which caused it and repeated until the server takes it. What you see of that
is a report arriving later than it used to, and a burst of changes to one task arriving as one report
carrying the youngest of them.

Event ids are stable. Version 1 built the id of an event from `System.nanoTime()`, so the same engine
event reported twice looked like two events. It is the task's id and the event's name now, so a
repetition is recognizable as one.

A user task is read where version 1 read it: in the listener, at the moment of the event. The
assignee, the candidates, the dates and the variables behind a `@TaskParam` parameter come from the
task the engine hands over. So a completed task reports what it saw. What travels to
the cockpit server afterwards is that report, not a second reading.

`@TaskParam` sees more than it did. Version 1 bound such a parameter from the variables local to the
task's execution. It is bound from every variable the task can see now, the process variables of the
enclosing scopes included, so a parameter which resolved before still resolves.

`BusinessCockpitService` is optional. Version 1 required the workflow service of a primary process to
inject it whether it used it or not. It is injected only where it is used now.

One thing your engine has to satisfy which version 1 never asked about: it has to write history.
Version 1 read a workflow's lifecycle from the Camunda Spring Boot starter's eventing, and this one
reads it from the engine's history. An engine whose history is switched off therefore ends the boot
with a message rather than leaving the cockpit without a single case. Every level from `activity`
upwards writes what is read, Camunda's default `audit` among them, so an engine you never lowered is
one you need not touch.

## What is gone

`group-hierarchy-bean-name` pointed at a bean which built the group hierarchy. The hierarchy is
configuration, and which groups may see a workflow module is answered by the
`WorkflowModuleDetailsProvider` bean.

`rest.log` switched a request log on. The REST client logs through SLF4J now, so the logging
configuration of your application does it: set the logger
`io.vanillabp.cockpit.bpms.api.v1_1.BpmsApi` to `DEBUG`.

The cockpit's own process-instance table is gone as well. Version 1 kept a table about the workflows it
had seen; what the cockpit needs is read from the engine when it is needed, and what has to survive a
crash is the outbox entry VanillaBP already writes.

Every key with its successor, including the ones which have none, is on the
[Configuration](Configuration) page.
