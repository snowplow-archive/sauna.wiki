<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**LOGGERS**](Loggers-setup-guide) > [**DYNAMODB LOGGER SETUP GUIDE**](DynamoDB-Logger-setup-guide)

## Contents

- 1\. [Overview](#overview)
- 2\. [Compatibility](#compatibility)
- 3\. [DynamoDB setup](#dynamodb-setup)
- 4\. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />

## Overview

This logger sends information about Sauna activity to a [DynamoDB](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) table.

A message to this logger is structured, i.e. it can only contain data conforming to a predefined scheme. For the moment, it has the following fields: `uid`, `name`, `status`, `description` and `lastModified`.

<a name="compatibility" />

## Compatibility

This logger was released in Sauna **version 0.1.0**.

<a name="dynamodb-setup" />

## DynamoDB setup

You should create a database as described in Amazon documentation.

<a name="sauna-setup" />

## Sauna setup

<a name="sauna-setup-avro-schema" />

### Avro Schema

The DynamoDB Logger must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.loggers/AmazonDynamodbConfig/avro/1-0-0][schema]

<a name="sauna-setup-example" />

### Example

We can enable this logger by placing the following Avro configurations to the configuration directory (the config files must use `.avro` or `.json` extensions):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.loggers/AmazonDynamodbConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "MyDynamodbLogger",
        "parameters": {
            "dynamodbTableName": "...",
            "dynamodbAwsRegion": "...",
            "dynamodbAwsAccessKeyId": "...",
            "dynamodbAwsSecretAccessKey": "..."
        }
    }
}
```

[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.loggers/AmazonDynamodbConfig/avro/1-0-0
