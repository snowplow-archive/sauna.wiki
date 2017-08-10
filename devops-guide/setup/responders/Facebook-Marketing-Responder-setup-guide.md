<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**Facebook Marketing Responder setup guide**](Facebook-Marketing-Responder-setup-guide)

**This responder has not yet been released.** 

_See also:_ [[Facebook Marketing Responder user guide]]

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [Facebook Marketing setup](#facebook-marketing-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets you interact with the [Facebook Marketing API][facebook-marketing-api], so you can market to your customers from inside Facebook.

<a name="compatibility" />

## Compatibility

This responder will be released in Sauna **version TBC**.

<a name="facebook-marketing-setup" />

## Facebook Marketing setup

* TREVOR TO ADD THESE INSTRUCTIONS
* You will need the App ID, App Secret and Access Token as provided in the section below

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro schema

The Facebook Marketing Responder must be configured using a self-describing Avro which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/FacebookMarketingConfig/avro/1-0-0](https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/FacebookMarketingConfig/avro/1-0-0)

Where:

* `appId` is the Facebook application ID as specified in the Credentials section
* `appSecret` is the Facebook application secret as specified in the Credentials section
* `accessToken` is the Facebook application access token as specified in the Credentials section

<a name="sauna-setup-example" />

### Example

We can enable this responder by placing following Avro configurations in the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/FacebookMarketingConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyFacebookMarketingResponder",
        "parameters": {
            "appId": "512106",
            "appSecret": "00a481eb2358fcb9566d",
            "accessToken": "1234567890........"
        }
    }
}
```

[facebook-marketing-api]: https://developers.facebook.com/docs/marketing-apis
