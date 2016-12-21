<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**SendGrid Responder setup guide**](SendGrid-Responder-setup-guide)

_See also:_ [[SendGrid Responder user guide]]

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [SendGrid setup](#sendgrid-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This responder lets your users export data from your event warehouse and upload this data to [SendGrid] [sendgrid] for use in email marketing.

<a name="compatibility" />
## Compatibility

This responder was released in Sauna **version 0.1.0**.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-avro-schema" />
### Schema

The Sendgrid responder must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.responders/SendgridConfig/avro/1-0-0][schema]

You can get `token` from your Sendgrid account.

<a name="sauna-setup-example" />
### Example

We can enable this responder by placing following Avro configurations to the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/SendgridConfig/avro/1-0-0",

    "data": {
        "id": "MySendgridResponder",
        "parameters": {
            "recipientsEnabled": true,
            "apiKeyId": "12348d23faaabcd"
        }
    }
}
```

[sendgrid]: https://sendgrid.com/
[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/SendgridConfig/avro/1-0-0
