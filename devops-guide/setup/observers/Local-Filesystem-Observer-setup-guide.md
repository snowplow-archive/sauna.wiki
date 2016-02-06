<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**OBSERVERS**](Observers-setup-guide) > [**Local Filesystem Observer setup guide**](Local-Filesystem-Observer-setup-guide)

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [Local filesystem setup](#local-filesystem-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This observer monitors a directory in the local filesystem for files landing; the arrival of files in the given path will trigger a responder action.

<a name="compatibility" />
## Compability

This observer was released in Sauna **version 0.1.0**.

<a name="local-filesystem-setup" />
## Local filesystem setup

Ensure:

* The directory exists on the same machine as the Sauna server is running on
* The directory is readable and writable (*TODO: Oleks does it need write yet?*) by Sauna

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The Local Filesystem Observer must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.observers/local_filesystem_config/jsonschema/1-0-0](https://xxx)

<a name="sauna-setup-example" />
### Example

We could enable this logger by running:

    $ sauna --observers $conf/observers ...

where the directory `$conf/observers` contained a file:

    $conf/observers/local_filesystem_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/local_filesystem_config/jsonschema/1-0-0",

    "data": {
        "enabled": true,
        "vendor": "com.snowplowanalytics",
        "name": "Local Filesystem Observer configuration",
        "parameters": {
            "path": "/opt/sauna/fla"
        }
    }
}
```
