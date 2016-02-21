<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**LOGGERS**](Loggers-setup-guide) > [**HipChat Logger setup guide**](HipChat-Logger-setup-guide)

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [HipChat setup](#hipchat-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This logger sends notifications about Sauna activity to a [HipChat](https://hipchat.com) room.

A message to HipChat logger is unstructured, i.e. it can contain any data. Just a string that will appear in your HipChat room.

<a name="compatibility" />
## Compatibility

This logger was released in Sauna **version 0.1.0**.

<a name="hipchat-setup" />
## HipChat setup

You should create a HipChat room and get it's id and token. Details can be found in HipChat [documentation](https://www.hipchat.com/docs/apiv2).

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The HipChat Logger must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.loggers/hipchat_config/jsonschema/1-0-0](https://xxx)

<a name="sauna-setup-example" />
### Example

We could enable this logger by running:

    $ sauna --loggers $conf/loggers ...

where the directory `$conf/loggers` contained a file:

    $conf/loggers/hipchat_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.loggers/hipchat_config/jsonschema/1-0-0",

    "data": {
        "enabled": true,
        "vendor": "com.snowplowanalytics",
        "name": "HipChat Logger configuration",
        "parameters": {
            "token": "...",
            "roomId": "..."
        }
    }
}
```
