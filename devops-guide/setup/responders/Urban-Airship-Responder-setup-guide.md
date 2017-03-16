<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**RESPONDERS**](Responders-setup-guide) > [**Urban Airship Responder setup guide**](Urban-Airship-Responder-setup-guide)

**This responder has not yet been implemented.** 
If you are interested in contributing this or sponsoring us to build this, please get in touch. 

_See also:_ [[Urban Airship Responder user guide]]

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [Urban Airship setup](#urban-airship-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This responder lets your users export data from your event warehouse and upload this data to [Urban Airship] [urban-airship] for use in mobile engagement.

<a name="compatibility" />

## Compatibility

This responder was released in Sauna **version 0.2.0**.

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-json-schema" />

### JSON Schema

The Urban Airship Responder must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.responders/urban_airship_config/jsonschema/1-0-0](https://xxx)

You can get `masterSecret` from your Urban Airship account.

<a name="sauna-setup-example" />

### Example

We could enable this logger by running:

    $ sauna --responders $conf/responders ...

where the directory `$conf/responders` contained a file:

    $conf/responders/urban_airship_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.responders/urban_airship_responder/jsonschema/1-0-0",

    "data": {
        "vendor": "com.snowplowanalytics",
        "name": "urban_airship_responder",
        "parameters": {
                    credentials:{
                              "<appKey1>": "<masterSecret1>"
                              "<appKey2>": "<masterSecret2>"
                                ..............
                                }
                       }
            }
}
```

[urban-airship]: https://www.urbanairship.com/
