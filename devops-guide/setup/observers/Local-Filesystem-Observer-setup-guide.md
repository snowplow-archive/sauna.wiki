<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**OBSERVERS**](Observers-setup-guide) > [**Local Filesystem Observer setup guide**](Local-Filesystem-Observer-setup-guide)

## Overview

This observer monitors a directory in the local filesystem for files landing; the arrival of files in the given path will trigger a responder action.

## Compability

This observer was released in Sauna **version 0.1.0**.

## Local filesystem setup

Ensure:

* The directory exists on the same machine as the Sauna server is running on
* The directory is readable and writable (*TODO: Oleks does it need write yet?*) by Sauna

## Sauna setup

### JSON Schema

The Local Filesystem Observer must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.observers/local_filesystem_config/jsonschema/1-0-0](https://xxx)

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
