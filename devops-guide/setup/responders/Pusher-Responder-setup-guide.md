<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**Pusher Responder setup guide**](Pusher-Responder-setup-guide)

**This responder has not yet been released.** 

_See also:_ [[Pusher Responder user guide]]

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [HipChat setup](#pusher-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets you get app data to your web, mobile and IoT devices via the [Pusher][pusher] real-time platform.

<a name="compatibility" />

## Compatibility

This responder will be released in Sauna **version TBC**.

<a name="pusher-setup" />

## Pusher setup

* Login to Pusher
* Click on "Create new app"
* Configure your app as appropriate and click "Create my app"
* Click on the App Keys tab
* You will need the Credentials provided in the section below

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro schema

The Pusher Responder must be configured using a self-describing Avro which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/PusherConfig/avro/1-0-0](https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/PusherConfig/avro/1-0-0)

Where:

* `appId` is the Pusher application ID as specified in the Credentials section
* `key` is the Pusher application key as specified in the Credentials section
* `secret` is the Pusher application secret as specified in the Credentials section
* `cluster` is the Pusher cluster which hosts the application as specified in the Credentials section. Can be one of "eu", "mt1", "us2", "ap1", "ap2"

<a name="sauna-setup-example" />

### Example

We can enable this responder by placing following Avro configurations in the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/PusherConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyPusherResponder",
        "parameters": {
            "triggerEventEnabled": true,
            "appId": "512106",
            "key": "1dd3011e7bad96b8692e",
            "secret": "00a481eb2358fcb9566d",
            "cluster": "eu"
        }
    }
}
```

[pusher]: https://pusher.com/
