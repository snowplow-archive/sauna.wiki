<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**OBSERVERS**](Observers-setup-guide) > [**Amazon S3 Observer setup guide**](Amazon-S3-Observer-setup-guide)

## Contents

- 1. [Overview](#overview)
- 2. [Compatibility](#compatibility)
- 3. [Amazon S3 setup](#amazon-s3-setup)
- 4. [Sauna setup](#sauna-setup)
  - 4.1 [Avro Schema](#sauna-setup-avro-schema)
  - 4.2 [Example](#sauna-setup-example)

<a name="overview" />
## Overview

This observer monitors an [Amazon S3] [amazon-s3] bucket (and optionally sub-path within that bucket) for files landing; the arrival of files in the given path will trigger a responder action.

<a name="compatibility" />
## Compatibility

This observer was released in Sauna **version 0.1.0**.

<a name="amazon-s3-setup" />
## Amazon S3 setup

You should create a bucket and add credentials to the config. Important note: this observer is subscribed to message queue, that receives events from buckets. So, you should [configure (no need for SNS)](http://docs.aws.amazon.com/AmazonS3/latest/dev/ways-to-add-notification-config-to-bucket.html) SQS to get messages from your S3 bucket.

You can find more straightforward instructions to set up notifications in our [[Integration testing]] guide.

<a name="sauna-setup" />
## Sauna setup

<a name="sauna-setup-avro-schema" />
### Avro Schema

The Amazon S3 Observer must be configured using a self-describing Avro which validates against this Schema:

[iglu:com.snowplowanalytics.sauna.observers/AmazonS3Config/avro/1-0-0][schema]

<a name="sauna-setup-example" />
### Example

We can enable this observer by placing following Avro configurations to the configuration directory (filename must have extension `.avro` or `.json`):

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.observers/AmazonS3Config/avro/1-0-0",

    "data": {
        "enabled": true,
        "id": "com.acme.MyBucketObserver",
        "parameters": {
            "awsRegion": "us-west-2",
            "awsAccessKeyId": "...",
            "awsSecretAccessKey": "...",
            "sqsName": "..."
        }
    }
}
```

`id` must be unique among all configuration files.
Filename can be anything, but must contain `.avro` (or `.json`) extension.

[amazon-s3]: http://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html
[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.observers/AmazonS3Config/avro/1-0-0
