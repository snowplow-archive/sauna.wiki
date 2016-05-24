<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**LOGGERS**](Loggers-setup-guide) > [**DynamoDB Logger setup guide**](DynamoDB-Logger-setup-guide)

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [DynamoDB setup](#dynamodb-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This logger sends manifestations about Sauna activity to a [DynamoDB](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) table.

A message to DynamoDB logger is structured, i.e. it can contain data with predefined scheme only. For the moment, it has following fields: `uid`, `name`, `status`, `description` and `lastModified`.

<a name="compatibility" />
## Compatibility

This logger was released in Sauna **version 0.1.0**.

<a name="dynamodb-setup" />
## DynamoDB setup

You should create a database as described in Amazon documentation.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The DynamoDB Logger must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.loggers/hipchat_config/jsonschema/1-0-0](https://xxx)

You will need a field `dynamodbTableName` in configuration. Note that DynamoDBLogger will take AWS credentials from ObserversConfig, so that data should be valid too.

<a name="sauna-setup-example" />
### Example

We could enable this logger by running:

    $ sauna --loggers $conf/loggers ...

where the directory `$conf/loggers` contained a file:

    $conf/loggers/dynamodb_config.json

and that file contained the following self-describing JSON:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.loggers/dynamodb_config/jsonschema/1-0-0",

    "data": {
        "enabled": true,
        "vendor": "com.snowplowanalytics",
        "name": "dynamodb_logger",
        "parameters": {
            "dynamodbTableName": "...",
            "dynamodbAwsRegion": "...",
            "dynamodbAwsAccessKeyId": "...",
            "dynamodbAwsSecretAccessKey": "..."
        }
    }
}
```
