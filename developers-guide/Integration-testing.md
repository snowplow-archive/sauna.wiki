<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVELOPERS**](Guide-for-developers) > [**Integration-testing**](Integration-testing)

## Initial configuration

Sauna integration tests depend on several settings that developer needs to provide. Some of them are required and some of them have Snowplow defaults, but can be overridden using environment variables. Here are these settings:

### Amazon

* `AWS_ACCESS_KEY_ID` - required
* `AWS_SECRET_ACCESS_KEY` - required
* `AWS_BUCKET_NAME` - defaults to "sauna-integration-test-bucket-staging"
* `AWS_QUEUE_NAME` - defaults to "sauna-integration-test-queue-staging"
* `AWS_REGION` - defaults to "us-east-1"

### Optimizely

* `OPTIMIZELY_TOKEN` - required
* `OPTIMIZELY_IMPORT_REGION` - defaults to "us-east-1"
* `OPTIMIZELY_PROJECT_ID` - defaults to "4034532101"
* `OPTIMIZELY_SERVICE_ID` - defaults to "4034482827"
* `OPTIMIZELY_DATASOURCE_ID` - defaults to "7082200340"

### Sendgird

* `SENDGRID_API_KEY_ID` - required

## AWS

Amazon Web Services have first-class support in Sauna. More specifically, we support AWS S3 observer from initial release.

To run integration tests dependent on AWS S3 you may need restrictive as possible IAM Policy.

Before creating IAM policy, you need to create S3 bucket coupled with SQS queue to receive notifications:

```bash
$ aws s3api create-bucket --bucket sauna-integration-test-bucket
```

Please, note that AWS resource names are global, so you probably will need to replace `sauna-integration-test-bucket` and `sauna-integration-test-queue` with your actual bucket and queue names.

Next step is to create SQS queue with a policy allowing S3 to push notifications into queue:

Create a SQS queue (replace queue name with your's):

```bash
$ aws sqs create-queue --queue-name sauna-integration-test-queue
```

Next, create file `snowplow-sauna-test-policy.json` with following content (notice that you need to replace `012345678912` with your 12-digit AWS Account Id and S3 bucket and SQS queue names):

```json
{
    "Policy": "{\"Version\":\"2008-10-17\",\"Id\":\"snowplowanalytics-sauna-test-policy\",\"Statement\":[{\"Sid\":\"snowplowanalytics-sauna-queue-sid\",\"Effect\":\"Allow\",\"Principal\":{\"AWS\":\"*\"},\"Action\":\"SQS:SendMessage\",\"Resource\":\"arn:aws:sqs:us-east-1:012345678912:sauna-integration-test-queue\",\"Condition\":{\"ArnLike\":{\"aws:SourceArn\":\"arn:aws:s3:*:*:sauna-integration-test-bucket\"}}}]}"
}
```

And run following command to apply above policy: 

```bash
$ aws sqs set-queue-attributes --queue-url https://queue.amazonaws.com/012345678912/sauna-integration-test-queue --attributes file://snowplow-sauna-test-policy.json
```

Last step in preparation is to make S3 push notifications to out queue.

Create file `snowplow-sauna-test-notification.json` with following content:

```json
{
    "QueueConfigurations": [
        {
            "Id": "snowplowanalytics-sauna-test-notification",
            "QueueArn": "arn:aws:sqs:us-east-1:719197435995:sauna-integration-test-queue",
            "Events": [
                "s3:ObjectCreated:*"
            ]
        }
    ]
}
```

And run following command to apply above configuration: 

```bash
$ aws s3api put-bucket-notification-configuration --bucket sauna-integration-test-bucket --notification-configuration file://snowplow-sauna-test-notification.json
```

## Policy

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
                "arn:aws:s3:::sauna-integration-test-bucket/*"
            ]
        },
        {
            "Sid": "Stmt1471525597024",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::sauna-integration-test-bucket"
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
                "arn:aws:sqs:us-east-1:012345678912:sauna-integration-test-queue"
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

Also don't forget to replace `012345678912` with your AWS Account ID and `sauna-integration-test-queue` and `sauna-integration-test-bucket` with SQS Queue and S3 Bucket respectively.
