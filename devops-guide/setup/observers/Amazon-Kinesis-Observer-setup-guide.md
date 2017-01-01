<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**OBSERVERS**](Observers-setup-guide) > [**Amazon Kinesis Observer setup guide**](Amazon-Kinesis-Observer-setup-guide)

**This responder has not yet been released.**

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [Amazon Kinesis setup](#amazon-kinesis-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This observer monitors an [Amazon Kinesis] [amazon-kinesis] bucket (and optionally sub-path within that bucket) for files landing; the arrival of files in the given path will trigger a responder action.

<a name="compatibility" />
## Compatibility

This observer was released in Sauna **version 0.1.0**.

<a name="amazon-kinesis-setup" />
## Amazon Kinesis setup




<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-avro-schema" />
### Avro Schema

The Amazon Kinesis Observer must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.observers/AmazonKinesisConfig/avro/1-0-0][schema]

<a name="sauna-setup-example" />
### Example

We can enable this observer by placing following Avro configurations to the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/AmazonKinesisConfig/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyStreamObserver",
        "parameters": {
            "awsRegion": "us-west-2",
            "awsAccessKeyId": "...",
            "awsSecretAccessKey": "...",
            "kinesisStreamName": "..."
        }
    }
}
```

`id` must be unique among all configuration files.
Filename can be anything, but must contain `.avro` (or `.json`) extension.

[amazon-kinesis]: http://docs.aws.amazon.com/AmazonKinesis/latest/dev/Welcome.html
[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.observers/AmazonKinesisConfig/avro/1-0-0
