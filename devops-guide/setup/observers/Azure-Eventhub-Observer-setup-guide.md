<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**OBSERVERS**](Observers-setup-guide) > [**Azure Eventhub Observer setup guide**](Azure-Eventhub-Observer-setup-guide)

**This responder has not yet been released.**

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [Azure Eventhub setup](#azure-eventhub-kinesis-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This observer consumes an [Azure Eventhub][eventhub] stream for records arriving; each record will be processed as a [Sauna command](Commands-for-analysts), which will trigger an appropriate responder action.

The Azure stream can be homogeneous (all commands trigger a single responder) or heterogeneous (commands trigger different responders).

<a name="compatibility" />

## Compatibility

This responder will be released in Sauna v0.4.0.

<a name="azure-evethub-setup" />

## Azure Eventhub setup

- Create a new namespace blade in the Azure portal
- Create a new eventhub under the newly created namespace blade setting the partition count and message retention.
- Obtain the management keys for the event hub and setup the Sauna config schema  
- Follow the steps more clearly defined in the tutorial

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro Schema

The Azure Eventhub Observer must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.observers/AzureEventHubConfig/avro/1-0-0][schema]

<a name="sauna-setup-example" />

### Example

We can enable this observer by placing following Avro configurations to the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/AzureEventhubConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyEventHubObserver",
        "parameters": {
            "namespace": {
                "name": "...",
            },
            "sharedAccessSignature": {
                "name": "....",
                "key": "...",
            },
            "storageAccount": {
            	"name": "...",
            	"key" : "..."
            }
        }
    }
}
```

Where:

* `id` uniquely defines this observer, and **is used to track which records have already been processed**
* `namespace.name` provides the service bus namespace name
* `sharedAccessSignature.name` is the shared access signtature key name
* `sharedAccessSignature.key` is the shared access signature key
* `storageAccount.name` is the storage account name
* `storageAccount.key` is the storage account key

<a name="troubleshooting" />

## Troubleshooting

[eventhub]: https://azure.microsoft.com/en-us/services/event-hubs/
[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.observers/AzureEventHubConfig/avro/1-0-0
