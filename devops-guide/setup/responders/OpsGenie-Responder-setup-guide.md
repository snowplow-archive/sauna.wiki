<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**OpsGenie Responder setup guide**](OpsGenie-Responder-setup-guide)

**This responder has not yet been released.** 

_See also:_ [[OpsGenie Responder user guide]]

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [OpsGenie setup](#opsgenie-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets you trigger alerts in the [OpsGenie][opsgenie] incident management platform.

<a name="compatibility" />

## Compatibility

This responder will be released in Sauna 0.3.0.

<a name="pusher-setup" />

## OpsGenie setup

* Login to OpsGenie
* ALEX TO COMPLETE THESE STEPS

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro schema

The OpsGenie Responder must be configured using a self-describing Avro which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/OpsGenieConfig/avro/1-0-0](https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/OpsGenieConfig/avro/1-0-0)

Where:

* `apiKey` is the OpsGenie API key used for authenticating API requests, as specified in the Credentials section

<a name="sauna-setup-example" />

### Example

We can enable this responder by placing following Avro configurations in the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/OpsGenieConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.OpsGenieResponder",
        "parameters": {
            "createAlertEnabled": true,
            "apiKey": "eb243592-faa2-4ba2-a551q-1afdf565c889"
        }
    }
}
```

[opsgenie]: https://opsgenie.com/
