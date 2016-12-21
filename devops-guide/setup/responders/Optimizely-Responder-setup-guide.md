<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**Optimizely Responder setup guide**](Optimizely-Responder-setup-guide)

_See also:_ [[Optimizely Responder user guide]]

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [Optimizely setup](#optimizely-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This responder lets you export user-level data from your event warehouse and upload this data to [Optimizely] [optimizely] in various formats for A/B testing.

It consist of two independent features, which can be enabled using according configuration keys (see below):

* Dynamic Customers Profiles Upload
* Targeting List upload

<a name="compatibility" />
## Compatibility

This responder was released in Sauna **version 0.1.0**.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-avro-schema" />
### Avro Schema

The Optimizely Responder must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.responders/OptimizelyConfig/avro/1-0-0][schema]

Note that currently the `awsRegion`, used for importing data into Optimizely, **must** be set to `us-east-1`. 
You can get `token` from your Optimizely account.

<a name="sauna-setup-example" />
### Example

We can enable this responder by placing following Avro configurations to the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/OptimizelyConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyOptimizelyResponder",
        "parameters": {
            "targetingListEnabled": true,
            "dynamicClientProfilesEnabled": true,
            "token": "47ab5c23f3ae29",
            "awsRegion": "us-east-1"
        }
    }
}
```

[optimizely]: https://www.optimizely.com/
[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/OptimizelyConfig/avro/1-0-0
