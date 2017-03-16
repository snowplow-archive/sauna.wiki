<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**OBSERVERS**](Observers-setup-guide) > [**LOCAL FILESYSTEM OBSERVER SETUP GUIDE**](Local-Filesystem-Observer-setup-guide)

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [Local filesystem setup](#local-filesystem-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This observer monitors a directory in the local filesystem - when a new file is created in the given path, Sauna will trigger a responder action.

<a name="compatibility" />

## Compability

This observer was released in Sauna **version 0.1.0**.

<a name="local-filesystem-setup" />

## Local filesystem setup

Ensure that:

* The directory exists on the same machine as the Sauna server is running on;
* The directory is readable and writable (as files will be deleted after they're processed) by Sauna.

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro Schema

The Local Filesystem Observer must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.observers/LocalFilesystemConfig/avro/1-0-0][schema]

<a name="sauna-setup-example" />

### Example

We can enable this observer by placing the following Avro configurations to the configuration directory (the config files must use `.avro` or `.json` extensions):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/LocalFilesystemConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "MyLocalObserver",
        "parameters": {
            "saunaRoot": "/opt/sauna"
        }
    }
}
```

The observer's `id` must be unique among all configuration files.

[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.observers/LocalFilesystemConfig/avro/1-0-0
