<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**HipChat Responder setup guide**](HipChat-Responder-setup-guide)

**This responder has not yet been implemented.** 

_See also:_ [[HipChat Responder user guide]]

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [MailChimp setup](#mailchimp-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This responder lets you communicate to your colleagues or partners via the [HipChat] [hipchat] IM platform.

<a name="compatibility" />
## Compatibility

This responder will be released in Sauna **version TBC**.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The HipChat Responder must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/hipchat_config/jsonschema/1-0-0](https://xxx)

ADD INSTRUCTIONS ON GETTING THIS FROM HIPCHAT.

<a name="sauna-setup-example" />
### Example

We could enable this responder by running:

    $ sauna --responders $conf/responders ...

where the directory `$conf/responders` contained a file:

    $conf/responders/hipchat_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/HipchatConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyHipchatResponder",
        "parameters": {
            "authToken": "vewxR9MgcPGpbfwxceDFx9p6LbMHUkdE9ZTcPRPq"
        }
    }
}
```

[hipchat]: https://www.hipchat.com/
