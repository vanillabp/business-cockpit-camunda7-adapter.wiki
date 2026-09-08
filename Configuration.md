This page names every key the Business Cockpit reads in an application whose workflows run on Camunda 7,
and the version-1 key each one replaces.

1. [Where the keys live](#where-the-keys-live)<br>
   The two sections an extension is configured in, which of them wins, and where the engine itself is
   configured.
1. [What the engine has to write](#what-the-engine-has-to-write)<br>
   The history the cockpit reads back, and the one detail a higher level buys you.
1. [Where the reports go](#where-the-reports-go)<br>
   The cockpit server's address or the Kafka brokers, and the rest of that connection.
1. [What a workflow module tells the cockpit](#what-a-workflow-module-tells-the-cockpit)<br>
   Where the module answers, how its forms are served and in which languages it reports.
1. [What one workflow or one user task says for itself](#what-one-workflow-or-one-user-task-says-for-itself)<br>
   The four keys a single workflow, or a single task of it, may differ from its module in.
1. [The version 1 keys and what they became](#the-version-1-keys-and-what-they-became)<br>
   Every key of the version-1 adapter with its successor, or with the reason it has none.

## Where the keys live

Every key the Business Cockpit reads lives below the two locations VanillaBP reserves for an extension:

```
vanillabp.extensions.business-cockpit.<key>
vanillabp.workflow-modules.<moduleId>.extensions.business-cockpit.<key>
```

A workflow module's value wins per key, and the module keeps whatever the global section says about the
rest, so a setting which is the same everywhere is written once at the top.

The Camunda 7 half of the cockpit adds no key of its own. What it has to know about an engine is the
tenant a workflow module is deployed under, and it reads that from `vanillabp.adapters.<id>.*`, which the
[VanillaBP Camunda 7 adapter](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration) owns.
Configure the engine there, and the cockpit follows.

## What the engine has to write

There is one thing about your engine the cockpit insists on: it has to write history, because that is
where a workflow's lifecycle and a finished user task are read from. Every Camunda level from
`activity` upwards writes what is read, and Camunda's default is `audit`, so this concerns you only if
something in your application switches the history off, and then the boot ends with a message naming
the events the engine no longer writes. Who was a candidate for a task the engine has already finished
with is the one thing which needs `full`, the only level at which Camunda keeps an identity-link log;
below it such a task is shown without candidates.

## Where the reports go

Exactly one transport is configured. Neither of them, or both, ends the boot with a message naming the
keys of both.

| Key | What it is |
|---|---|
| `rest.base-url` | The address of the cockpit server's BPMS API, and with it the choice of the REST transport |
| `rest.username` | The user of the basic authentication the server expects, where it expects one |
| `rest.password` | The password belonging to it |
| `rest.authentication.oauth.base-url` | Where tokens are issued, and with it the choice of the client-credentials flow |
| `rest.authentication.oauth.client-id`, `rest.authentication.oauth.client-secret` | The client the token is asked for |
| `rest.authentication.oauth.basic` | `true` sends the client in an `Authorization` header rather than in the token request |
| `rest.connect-timeout`, `rest.read-timeout` | How long connecting and answering may take, written as a span of time such as `1500ms` or `PT20S` |
| `rest.proxy.host`, `rest.proxy.port` | The HTTP proxy the cockpit server is reached through |
| `rest.proxy.username`, `rest.proxy.password` | The user that proxy expects, where it expects one |
| `rest.verify-ssl` | `false` switches the certificate check off altogether |
| `rest.ssl-truststore-filename`, `rest.ssl-truststore-password` | The PKCS12 file the server's certificate is checked against |
| `kafka.bootstrap-servers` | The brokers, and with them the choice of the Kafka transport |
| `kafka.topics.user-task` | The topic user-task reports go to |
| `kafka.topics.workflow` | The topic workflow reports go to |
| `kafka.topics.workflow-module` | The topic a workflow module registers itself on |
| `kafka.properties.<name>` | Any further producer setting, handed to the client unchanged |
| `template-loader-path` | The directory the title templates are loaded from |

There is no key switching a request log on: the REST client logs through SLF4J, so the logging
configuration of your application does it. Set the logger
`io.vanillabp.cockpit.bpms.api.v1_1.BpmsApi` to `DEBUG` to see what is sent.

## What a workflow module tells the cockpit

These are usually written per workflow module, because that is what they are about.

| Key | What it is |
|---|---|
| `workflow-module-uri` | Where the module answers the cockpit's provider APIs |
| `ui-uri-type` | `EXTERNAL` or `WEBPACK_MF_REACT` |
| `ui-uri-path` | Where the module's forms are served from |
| `i18n-languages` | The languages titles are reported in, comma separated |
| `bpmn-description-language` | The language the names in the BPMN files are written in; mandatory without templates |
| `group-hierarchy.<group>` | Which groups a group stands for, comma separated |
| `template-path` | The segment this module contributes to the template lookup path |

A gap is reported at startup, and every gap of the application is reported in one boot, each line naming
the key which fixes it.

## What one workflow or one user task says for itself

Three of the module's keys mean something for a single workflow as well, and one of them for a single
user task. Both levels stand inside the module's own extension section, below `workflows`, and the most
specific value wins per key: what a workflow says beats what its module says, and what a user task says
beats both.

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      extensions:
        business-cockpit:
          i18n-languages: en, de
          bpmn-description-language: en
          workflows:
            TaxiRide:
              i18n-languages: fr
              bpmn-description-language: fr
              template-path: rides
              user-tasks:
                approve:
                  template-path: approval
```

| Key | What it is |
|---|---|
| `workflows.<wf>.i18n-languages` | The languages this workflow's titles are reported in |
| `workflows.<wf>.bpmn-description-language` | The language this workflow's BPMN names are written in |
| `workflows.<wf>.template-path` | The segment this workflow contributes to the template lookup path |
| `workflows.<wf>.user-tasks.<task>.template-path` | The segment this user task contributes |

The module still has to name `i18n-languages` and `bpmn-description-language`; a workflow which says
nothing is a workflow reported the way its module is. Version 1 wrote these below
`vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit`, outside the section VanillaBP reserves for an
extension, which is a place Quarkus would not carry them from.

## The version 1 keys and what they became

Version 1 of the Business Cockpit configured the same things below `vanillabp.cockpit` and
`vanillabp.workflow-modules.<id>.cockpit`. The version 2 column below is relative to
`vanillabp.extensions.business-cockpit` for a global key and to
`vanillabp.workflow-modules.<id>.extensions.business-cockpit` for one of a workflow module, so a key
which reads the same in both columns kept its name and only changed the section around it.

| Version 1, below `vanillabp.cockpit` | Version 2 |
|---|---|
| `rest.base-url` | `rest.base-url` |
| `rest.authentication.username` | `rest.username` |
| `rest.authentication.password` | `rest.password` |
| `rest.authentication.basic` | gone; a configured user name is what switches basic authentication on |
| `rest.authentication.oauth.base-url`, `.client-id`, `.client-secret`, `.basic` | the same keys |
| `rest.connect-timeout`, `rest.read-timeout` | the same keys, written as a span of time (`1500ms`, `PT20S`) rather than as a number of milliseconds |
| `rest.proxy.host`, `.port`, `.username`, `.password` | the same keys |
| `rest.verify-ssl`, `rest.ssl-truststore-filename`, `rest.ssl-truststore-password` | the same keys |
| `rest.log` | gone; the client logs through SLF4J, so set the logger `io.vanillabp.cockpit.bpms.api.v1_1.BpmsApi` to `DEBUG` |
| `rest.additional-get-parameters.<name>` | gone; it appended query parameters to GET requests, and every report is a POST |
| `rest.retry.enabled`, `.max-attempts`, `.period`, `.max-period` | `vanillabp.outbox.*`, which is where a report waiting to be repeated is configured now |
| `kafka.topics.user-task`, `kafka.topics.workflow`, `kafka.topics.workflow-module` | the same keys |
| `kafka.group-id-suffix` | gone; it made a consumer group unique, and the extension only produces |
| `template-loader-path` | `template-loader-path` |
| `user-tasks-enabled`, `workflow-list-enabled` | gone; an application which wants neither half of the cockpit leaves the extension out of its dependencies |
| `jwt.hmacSHA256-base64`, `jwt.cookie.*` | gone; the version-1 adapter bound them and never used them, and the cockpit server configures its own tokens |

The brokers and the producer settings did not stand below `vanillabp.cockpit` at all: version 1 took
them from what the application had configured for Spring Kafka. The extension builds its own producer
now, so it reads them itself.

| Version 1, of the application | Version 2 |
|---|---|
| `spring.kafka.bootstrap-servers` | `kafka.bootstrap-servers` |
| `spring.kafka.producer.*` | `kafka.properties.*` |
| `workerId` | gone; it named the instance a report came from, and the extension takes the host name for that |

| Version 1, below `vanillabp.workflow-modules.<id>.cockpit` | Version 2 |
|---|---|
| `workflow-module-uri`, `ui-uri-type`, `ui-uri-path` | the same keys |
| `i18n-languages`, `bpmn-description-language`, `template-path` | the same keys |
| `group-hierarchy` | `group-hierarchy.<group>`, one entry per group |
| `group-hierarchy-bean-name` | gone; the hierarchy is configuration now, and which groups may see the module is answered by the `WorkflowModuleDetailsProvider` bean |

| Version 1, below `vanillabp.workflow-modules.<id>.workflows.<wf>` | Version 2, below the workflow module's own section |
|---|---|
| `cockpit.bpmn-description-language` | `workflows.<wf>.bpmn-description-language` |
| `cockpit.i18n-languages` | `workflows.<wf>.i18n-languages` |
| `cockpit.template-path` | `workflows.<wf>.template-path` |
| `user-tasks.<task>.cockpit.template-path` | `workflows.<wf>.user-tasks.<task>.template-path` |

Every key which described the connection to the cockpit server survived, down to the proxy and the
truststore, and so did the four keys a single workflow or user task was described with. What went is
what the extension no longer has to be told. A configured user name already says that basic
authentication is wanted. A request log is the logging configuration's business. A consumer group is of
no interest to something which only produces, and a group hierarchy written as configuration needs no
bean to build it. The two switches which turned the halves of the cockpit off went for a blunter
reason: an application which wants neither leaves the extension out of its dependencies.

What else changes for an application coming from version 1 is on
[Migrating from Version 1](Migrating-from-version-1).
