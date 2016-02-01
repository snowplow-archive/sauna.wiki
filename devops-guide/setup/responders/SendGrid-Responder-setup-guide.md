<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**SendGrid Responder setup guide**](SendGrid-Responder-setup-guide)

## Overview

This responder lets your users export data from your event warehouse and upload this data to [SendGrid] [sendgrid] for use in email marketing.

## Compability

This responder was released in Sauna **version 0.1.0**.

## SendGrid setup

Section to come.

## Sauna setup

### JSON Schema

The SendGrid Responder must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/sendgrid_config/jsonschema/1-0-0](https://xxx)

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
        "enabled": true,
        "vendor": "com.snowplowanalytics",
        "name": "SendGrid Responder configuration",
        "parameters": {
            "path": "/opt/sauna/fla"
        }
    }
}
```

[sendgrid]: http://xxx
