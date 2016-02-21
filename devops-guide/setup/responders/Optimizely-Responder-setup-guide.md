<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**Optimizely Responder setup guide**](Optimizely-Responder-setup-guide)

_See also:_ [[Optimizely Responder user guide]]

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [Optimizely setup](#optimizely-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This responder lets you export user-level data from your event warehouse and upload this data to [Optimizely] [optimizely] in various formats for A/B testing.

<a name="compatibility" />
## Compatibility

This responder was released in Sauna **version 0.1.0**.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The Optimizely Responder must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/optimizely_config/jsonschema/1-0-0](https://xxx)

Note that currently the `awsRegion`, used for importing data into Optimizely, **must** be set to `us-east-1`. 
You can get `token` from your Optimizely account.

<a name="sauna-setup-example" />
### Example

We could enable this logger by running:

    $ sauna --responders $conf/responders ...

where the directory `$conf/responders` contained a file:

    $conf/responders/optimizely_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/optimizely_config/jsonschema/1-0-0",

    "data": {
        "vendor": "com.snowplowanalytics",
        "name": "Optimizely Responder configuration",
        "targetingListEnabled": true,
        "dynamicClientProfilesEnabled": true,
        "parameters": {
            "token": "47ab5c23f3ae29",
            "awsRegion": "us-east-1"
        }
    }
}
```

[optimizely]: https://www.optimizely.com/
