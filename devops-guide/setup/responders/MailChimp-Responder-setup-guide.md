<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**MailChimp Responder setup guide**](MailChimp-Responder-setup-guide)

**This responder has not yet been implemented.** 
If you are interested in contributing this or sponsoring us to build this, please get in touch. 


_See also:_ [[MailChimp Responder user guide]]

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [MailChimp setup](#mailchimp-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets your users export data from your event warehouse and upload this data to [MailChimp] [mailchimp] for use in email marketing.

<a name="compatibility" />

## Compatibility

This responder will be released in Sauna **version TBC**.

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-json-schema" />

### JSON Schema

The MailChimp Responder must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/mailchimp_config/jsonschema/1-0-0](https://xxx)

You can get `apiKey` from your MailChimp account.

<a name="sauna-setup-example" />

### Example

We could enable this logger by running:

    $ sauna --responders $conf/responders ...

where the directory `$conf/responders` contained a file:

    $conf/responders/mailchimp_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/mailchimp_responder/jsonschema/1-0-0",

    "data": {
        "vendor": "com.snowplowanalytics",
        "name": "mailchimp_responder",
        "parameters": {
            "apiKey": "7de500d3fdcd69a1f210b8023af847d0-us9"
        }
    }
}
```

[mailchimp]: http://mailchimp.com/
