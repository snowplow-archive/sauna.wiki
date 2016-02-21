<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**SendGrid Responder setup guide**](SendGrid-Responder-setup-guide)

_See also:_ [[SendGrid Responder user guide]]

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [SendGrid setup](#sendgrid-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This responder lets your users export data from your event warehouse and upload this data to [SendGrid] [sendgrid] for use in email marketing.

<a name="compatibility" />
## Compatibility

This responder was released in Sauna **version 0.1.0**.

<a name="sendgrid-setup" />
## SendGrid setup

Section to come.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The SendGrid Responder must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/sendgrid_config/jsonschema/1-0-0](https://xxx)

<a name="sauna-setup-example" />
### Example

We could enable this logger by running:

    $ sauna --responders $conf/responders ...

where the directory `$conf/responders` contained a file:

    $conf/responders/sendgrid_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/local_filesystem_config/jsonschema/1-0-0",

    "data": {
        "recipientsEnabled": true,
        "vendor": "com.snowplowanalytics",
        "name": "SendGrid Responder configuration",
        "parameters": {
            "token": "47ab5c23f3ae29"
        }
    }
}
```

[sendgrid]: https://sendgrid.com/
