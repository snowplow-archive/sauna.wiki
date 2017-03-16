<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**LOGGERS**](Loggers-setup-guide) > [**HIPCHAT LOGGER SETUP GUIDE**](HipChat-Logger-setup-guide)

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [HipChat setup](#hipchat-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This logger sends notifications about Sauna activity to a [HipChat](https://hipchat.com) room.

A message to this logger is unstructured, i.e. it can contain any data - the message will appear in your HipChat room as a plain string.

<a name="compatibility" />

## Compatibility

This logger was released in Sauna **version 0.1.0**.

<a name="hipchat-setup" />

## HipChat setup

You should create a HipChat room and get its' id and token. Details can be found in HipChat [documentation](https://www.hipchat.com/docs/apiv2).

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro Schema

The HipChat Logger must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.loggers/HipchatConfig/avro/1-0-0][schema]

<a name="sauna-setup-example" />

### Example

We can enable this logger by placing the following Avro configurations to the configuration directory (the config files must use `.avro` or `.json` extensions):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.loggers/HipchatConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "MyHipchat",
        "parameters": {
            "token": "...",
            "roomId": "..."
        }
    }
}
```

[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.loggers/HipchatConfig/avro/1-0-0
