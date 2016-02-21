<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**OBSERVERS**](Observers-setup-guide) > [**Amazon S3 Observer setup guide**](Amazon-S3-Observer-setup-guide)

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [Amazon S3 setup](#amazon-s3-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [JSON Schema](#sauna-setup-json-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This observer monitors an [Amazon S3] [amazon-s3] bucket (and optionally sub-path within that bucket) for files landing; the arrival of files in the given path will trigger a responder action.

<a name="amazon-s3-setup" />
## Amazon S3 setup

You should create a bucket and add credentials to the config. Important note: this observer is subscribed to message queue, that receives events from buckets. So, you should [configure (no need for SNS)](http://docs.aws.amazon.com/AmazonS3/latest/dev/ways-to-add-notification-config-to-bucket.html) SQS to get messages from your S3 bucket.


<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-json-schema" />
### JSON Schema

The Amazon S3 Observer must be configured using a self-describing JSON which validates against this JSON Schema:

[iglu:com.snowplowanalytics.sauna.observers/amazon_s3_config/jsonschema/1-0-0](https://xxx)

<a name="sauna-setup-example" />
### Example

We could enable this logger by running:

    $ sauna --observers $conf/observers ...

where the directory `$conf/observers` contained a file:

    $conf/observers/aws_config.json

and that file contained the following self-describing JSON:

**TODO: Oleks to fill in below.**

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/amazon_s3_config/jsonschema/1-0-0",

    "data": {
        "enabled": true,
        "vendor": "com.snowplowanalytics",
        "name": "Amazon S3 Observer configuration",
        "parameters": {
            "awsRegion": "us-west-2",
            "awsAccessKeyId": "...",
            "awsSecretAccessKey": "...",
            "dynamodbTableName": "...",
            "sqsName": "..."
        }
    }
}
```

[amazon-s3]: xxx