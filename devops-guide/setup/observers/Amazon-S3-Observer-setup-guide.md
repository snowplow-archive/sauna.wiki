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

To use S3 Observer you will need to make preparation step in AWS Console. If you already have S3 bucket and SQS queue receiving notifications - you may want to skip this section.

At the end of this section you'll have an S3 bucket which pushes notifications to configured AWS SQS Queue. Notice that below steps assume your bucket and queue will be configured in most-restrictive manner, you may want to grant them additional permissions if this is necessary.

```bash
$ aws s3api create-bucket --bucket sauna-landing-bucket
```

Please, note that AWS resource names are global, so you will need to replace `sauna-landing-bucket` and `sauna-notifications-queue` with your actual bucket and queue names.

Next step is to create SQS queue with a policy allowing S3 to push notifications into queue:

Create a SQS queue (replace queue name with your's):

```bash
$ aws sqs create-queue --queue-name sauna-notifications-queue
```

Next, create file `snowplow-sauna-observer-policy.json` with following content (notice that you need to replace `012345678912` with your 12-digit AWS Account Id and S3 bucket and SQS queue names):

```json
{
    "Policy": "{\"Version\":\"2008-10-17\",\"Id\":\"snowplow-sauna-observer-policy\",\"Statement\":[{\"Sid\":\"snowplowanalytics-sauna-queue-sid\",\"Effect\":\"Allow\",\"Principal\":{\"AWS\":\"*\"},\"Action\":\"SQS:SendMessage\",\"Resource\":\"arn:aws:sqs:us-east-1:012345678912:sauna-notifications-queue\",\"Condition\":{\"ArnLike\":{\"aws:SourceArn\":\"arn:aws:s3:*:*:sauna-landing-bucket\"}}}]}"
}
```

And run following command to apply above policy: 

```bash
$ aws sqs set-queue-attributes --queue-url https://queue.amazonaws.com/012345678912/sauna-notifications-queue --attributes file://snowplow-sauna-observer-policy.json
```

Last step in preparation is to make S3 push notifications to out queue.

Create file `snowplow-sauna-notification.json` with following content:

```json
{
    "QueueConfigurations": [
        {
            "Id": "snowplow-sauna-notification",
            "QueueArn": "arn:aws:sqs:us-east-1:719197435995:sauna-notifications-queue",
            "Events": [
                "s3:ObjectCreated:*"
            ]
        }
    ]
}
```

And run following command to apply above configuration: 

```bash
$ aws s3api put-bucket-notification-configuration --bucket sauna-landing-bucket --notification-configuration file://snowplow-sauna-notification.json
```

### Policy

And here's an example of an actual Policy that can list/put/delete S3 objects and send receive notifications to AWS SQS.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1471525597004",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:DeleteObject",
                "s3:PutObject",
                "s3:GetBucketNotification",
                "s3:PutBucketNotification"
            ],
            "Resource": [
                "arn:aws:s3:::sauna-landing-bucket/*"
            ]
        },
        {
            "Sid": "Stmt1471525597024",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::sauna-landing-bucket"
            ]
        },
        {
            "Sid": "Stmt1471525908000",
            "Effect": "Allow",
            "Action": [
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage"
            ],
            "Resource": [
                "arn:aws:sqs:us-east-1:012345678912:sauna-notifications-queue"
            ]
        },
        {
            "Sid": "Stmt1471525908001",
            "Effect": "Allow",
            "Action": [
                "sqs:ListQueues"
            ],
            "Resource": [
                "arn:aws:sqs:us-east-1:012345678912:*"
            ]
        }
    ]
}
```

Also don't forget to replace `012345678912` with your AWS Account ID and `sauna-notifications-queue` and `sauna-landing-bucket` with SQS Queue and S3 Bucket respectively.

Also, you can check out more detailed [AWS documentation page](http://docs.aws.amazon.com/AmazonS3/latest/dev/ways-to-add-notification-config-to-bucket.html) to get messages from your S3 bucket.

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
            "sqsQueueName": "..."
        }
    }
}
```

`id` must be unique among all configuration files.
Filename can be anything, but must contain `.avro` (or `.json`) extension.

[amazon-s3]: http://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html
[schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.sauna.observers/AmazonS3Config/avro/1-0-0
