<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**LOGGERS**](Loggers-setup-guide) > [**HipChat Logger setup guide**](HipChat-Logger-setup-guide)

## Overview

This logger sends notifications about Sauna activity to a [HipChat](https://hipchat.com) room.

## Compability

This logger was released in Sauna **version 0.1.0**.

## HipChat setup

Section to come.

## Sauna setup

### JSON Schema

The HipChat Logger must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.loggers/hipchat_config/jsonschema/1-0-0](https://xxx)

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
            "token": "GFHewcn434hd",
            "roomId": "5647392"
        }
    }
}
```
