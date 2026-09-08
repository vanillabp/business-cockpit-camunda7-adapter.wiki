An application which ran the version-1 Business Cockpit adapter for Camunda 7 keeps its Java code:
`@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, `@DetailsEvent`, the prefilled details objects
and `BusinessCockpitService` are what they were. What changes is the dependency, the configuration and
a handful of behaviours the cockpit shows you.

1. [The dependency](#the-dependency)
1. [The configuration](#the-configuration)
1. [What the cockpit shows differently](#what-the-cockpit-shows-differently)
1. [What is gone](#what-is-gone)

## The dependency

Version 1 was one artifact of the cockpit repository, `io.vanillabp.businesscockpit:camunda7`. It is
replaced by the artifact of this repository, which comes in a variant per platform, see
[Getting started](Home#getting-started). Version 1 had no Quarkus variant at all.

The version-1 adapter depended on VanillaBP 1's `spring-boot-support`, which is why it could only run
inside a Spring Boot application and only next to VanillaBP's own Camunda 7 adapter of the same
release. This one is an extension of the VanillaBP core and depends on nothing of the sort.

## The configuration

Every key moved from `vanillabp.cockpit` to `vanillabp.extensions.business-cockpit`, and from
`vanillabp.workflow-modules.<id>.cockpit` to
`vanillabp.workflow-modules.<id>.extensions.business-cockpit`. The full table, key by key, is on the
[Configuration](Configuration) page.

Nothing is silently ignored: a version-1 key left in place has no effect, and the extension ends the
boot naming the version-2 key it is missing.

## What the cockpit shows differently

**Every user task appears.** Version 1 reported a user task only when a `@UserTaskDetailsProvider`
matched it, and dropped the event otherwise without saying so. Now every user task of a deployed
process is reported, and a provider decides how much the cockpit shows about it rather than whether it
shows it. Expect tasks in the cockpit which were not there before; give them a provider or a template
if their BPMN name is not the title you want.
[(why)](https://github.com/vanillabp/businesscockpit-camunda7-adapter/blob/main/DECISIONS.md#2-every-user-task-is-reported-whether-or-not-the-application-enriches-it)

**Nothing is lost when the cockpit server is down.** Version 1 sent its reports after the transaction
committed and forgot them when the send failed. A report is now an outbox entry written in the same
transaction as the work which caused it, retried until the server takes it. The consequence you can
see is that a report may arrive later than it used to, and that a burst of changes to one task arrives
as one report carrying the current state.

**Event ids are stable.** Version 1 built the id of an event from `System.nanoTime()`, so the same
engine event reported twice looked like two events. It is the task's id and the event's name now, so a
repetition is recognizable as one.

**A user task is read when the report is sent, not when the event happened.** The assignee, the
candidates, the dates and the variables a `@TaskParam` parameter is bound from are read at that point.
A task which the engine has finished with by then is read from history, and history keeps neither the
candidates nor the variables, so those are empty rather than what they were at the moment of the
event.

**`@TaskParam` sees more.** Version 1 bound such a parameter from the variables local to the task's
execution. It is now bound from every variable the task can see, which includes the process variables
of the enclosing scopes. A parameter which resolved before still resolves.

**`BusinessCockpitService` is optional.** Version 1 required the workflow service of a primary process
to inject it whether it used it or not. It is injected only where it is used now.

## What is gone

- **`user-tasks-enabled` and `workflow-list-enabled`.** An application which wants neither half of the
  cockpit leaves the extension out of its dependencies.
- **`group-hierarchy-bean-name`.** The hierarchy is configuration, written under
  `group-hierarchy.<group>`.
- **The process-instance table.** Version 1 kept a table of its own about the workflows it had seen.
  There is none: what the cockpit needs is read from the engine when it is needed.
