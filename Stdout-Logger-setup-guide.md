<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**LOGGERS**](Loggers-setup-guide) > [**Stdout Logger setup guide**](Stdout-Logger-setup-guide)

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [Stdout setup](#stdout-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This logger can be used for both structured and unstructured messages. It writes messages in standard output stream.

<a name="compatibility" />
## Compatibility

This logger was released in Sauna **version 0.1.0**.

<a name="stdout-setup" />
## Stdout setup

Stdout Logger has no requirements for setup.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The Stdout Logger must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.loggers/hipchat_config/jsonschema/1-0-0](https://xxx)

<a name="sauna-setup-example" />
### Example

We could enable this logger by running:

    $ sauna --loggers $conf/loggers ...

where the directory `$conf/loggers` contained a file:

    $conf/loggers/stdout_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.loggers/stdout_config/jsonschema/1-0-0",

    "data": {
        "enabled": true,
        "vendor": "com.snowplowanalytics",
        "name": "stdout_logger",
        "parameters": {}
    }
}
```
