<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**Slack Responder setup guide**](Slack-Responder-setup-guide)

**This responder has not yet been released.** 

_See also:_ [[Slack Responder user guide]]

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [Slack setup](#slack-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets you communicate with your team via the [Slack][slack] messaging platform.

<a name="compatibility" />

## Compatibility

This responder will be released in Sauna **version TBC**.

<a name="slack-setup" />

## Slack setup

The Slack responder uses [incoming webhooks][incoming-webhooks] - simple integrations that can be used to post messages from external sources into Slack. To set up an incoming webhook in your Slack channel,

- Log in to your Slack team as a Team Owner or Administrator.

- Go to _Manage → Custom Integrations → Incoming WebHooks → Add Configuration_, or use [this link] [new-incoming-webhook] to jump to the page immediately.

- Specify the channel that you want to send messages to (e.g. `#general`), then click on _Add Incoming Webhooks Integration_ to create a new webhook.

- Scroll down to the **Integration Settings** section and copy the Webhook URL to the Sauna config. (It should be of the form `https://hooks.slack.com/services/Txxx/Byyy/ZZZ`.) The responder should now be able to send messages to the Slack channel that you've specified previously.

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro schema

The Slack Responder must be configured using a self-describing Avro which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/SlackConfig/avro/1-0-0][schema]

<a name="sauna-setup-example" />

### Example

The responder can be enabled by placing the following Avro config in the configuration directory (in an `.avro` or `.json` file):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/SlackConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MySlackResponder",
        "parameters": {
            "sendMessageEnabled": true,
            "webhookUrl": "https://hooks.slack.com/services/Txxx/Byyy/ZZZ"
        }
    }
}
```

[slack]: https://slack.com/
[incoming-webhooks]: https://api.slack.com/incoming-webhooks
[new-incoming-webhook]: https://my.slack.com/services/new/incoming-webhook/

[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/SlackConfig/avro/1-0-0
