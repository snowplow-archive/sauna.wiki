<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**SENDGRID RESPONDER SETUP GUIDE**](SendGrid-Responder-setup-guide)

_**See also:** [[SendGrid Responder user guide]]._

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [SendGrid setup](#sendgrid-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets your users export data from your event warehouse and upload this data to [SendGrid][sendgrid] for use in email marketing.

<a name="compatibility" />

## Compatibility

This responder was released in Sauna **version 0.1.0**.

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Schema

The SendGrid responder must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.responders/SendgridConfig/avro/1-0-0][schema]

You can get `apiKeyId` from your SendGrid account.

<a name="sauna-setup-example" />

### Example

We can enable this responder by placing the following Avro configurations to the configuration directory (the config files must use `.avro` or `.json` extensions):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/SendgridConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "MySendgridResponder",
        "parameters": {
            "recipientsEnabled": true,
            "apiKeyId": "12348d23faaabcd"
        }
    }
}
```

**NOTE:** in Sauna v0.3.0, we will release a new configuration file version:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/SendgridConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "MySendgridResponder",
        "parameters": {
            "recipientsEnabled": true,
            "sendEmailEnabled": true,
            "apiKeyId": "12348d23faaabcd"
        }
    }
}
```

[sendgrid]: https://sendgrid.com/
[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/SendgridConfig/avro/1-0-0
