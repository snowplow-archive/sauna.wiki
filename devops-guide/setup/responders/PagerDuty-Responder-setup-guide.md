<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**PagerDuty Responder setup guide**](PagerDuty-Responder-setup-guide)

**This responder has not yet been released.** 

_See also:_ [[PagerDuty Responder user guide]]

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [PagerDuty setup](#pagerduty-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [Avro schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This responder lets you send events to the [PagerDuty][pagerduty] incident management platform. These events can either trigger a new incident, forwarding it to various monitoring tools and ticketing systems, or acknowledge and fix existing incidents.

<a name="compatibility" />
## Compatibility

This responder will be released in Sauna **version TBC**.

<a name="pagerduty-setup" />
## PagerDuty setup

The PagerDuty responder can be used with any "Generic API" integration in PagerDuty. If you don't already have a "Generic API" integration, you should [create one][generic-api-service]:

- In your account, under the Services tab, click _"Add New Service"_.

- Select _"Use our API Directly"_ from the _Integration Type_ menu and enter a name for the service.

- Enter a name for the service and specify its' _Escalation Policy_, _Notification Urgency_, and _Incident Behaviour_.

- Click the _"Add Service"_ button.

- Once the service is created, you'll be taken to the _Integrations_ tab for that service. On this page, you'll see an _"Integration Key"_ column - use this key within the Sauna config.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-avro-schema" />
### Avro schema

The PagerDuty Responder must be configured using a self-describing Avro which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/PagerDutyConfig/avro/1-0-0] [schema]

<a name="sauna-setup-example" />
### Example

The responder can be enabled by placing the following Avro config in the configuration directory (in an `.avro` or `.json` file):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/PagerDutyConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.PagerDutyResponder",
        "parameters": {
            "createEventEnabled": true,
            "serviceKey": "e6Your6b5Integratione679Keyde4d3"
        }
    }
}
```

[pagerduty]: https://www.pagerduty.com/
[generic-api-service]: https://support.pagerduty.com/hc/en-us/articles/202830340-Creating-a-Generic-API-Service

[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.responders/PagerDutyConfig/avro/1-0-0
