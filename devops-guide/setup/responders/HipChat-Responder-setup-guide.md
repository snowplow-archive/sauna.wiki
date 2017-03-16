<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**HipChat Responder setup guide**](HipChat-Responder-setup-guide)

**This responder has not yet been released.** 

_See also:_ [[HipChat Responder user guide]]

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [HipChat setup](#hipchat-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets you communicate with your colleagues or partners via the [HipChat] [hipchat] messaging platform.

<a name="compatibility" />

## Compatibility

This responder will be released in Sauna **version TBC**.

<a name="hipchat-setup" />

## HipChat setup

* Login to HipChat as an administrator
* Click on Integrations in the secondary navigation
* From the dropdown on the left, choose the room you want to be able to send notifications to via Sauna
* Click on Build your own integration
* Add a name for your integration, e.g. Sauna and click Create
* On the next screen, look for `https://snowplowanalytics.hipchat.com/v2/room/3478021/notification?auth_token=<< TOKEN >>`. You will need the `<< TOKEN >>` value below

**Please note that this setup only authenticates the HipChat Responder to a single room. Commands to send notifications to another room, and non-notification-related HipChat commands, will fail.**

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro schema

The HipChat Responder must be configured using a self-describing Avro which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/HipchatConfig/avro/1-0-0](https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/HipchatConfig/avro/1-0-0)

Where `authToken` is the HipChat authentication token providing access to a specific room.

<a name="sauna-setup-example" />

### Example

We can enable this responder by placing following Avro configurations in the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/HipchatConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyHipchatResponder",
        "parameters": {
            "sendRoomNotificationEnabled": true,
            "authToken": "vewxR9MgcPGpbfwxceDFx9p6LbMHUkdE9ZTcPRPq"
        }
    }
}
```

[hipchat]: https://www.hipchat.com/
