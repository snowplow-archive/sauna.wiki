<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVELOPERS**](Guide-for-developers)  > [**Integration-testing**](Integration-testing)

## AWS

Amazon Web Services have first-class support in Sauna. More specifically, we support AWS S3 observer from initial release.

To run integration tests dependent on AWS S3 you may need restrictive as possible IAM Policy.

Before creating IAM policy, you need to create S3 bucket coupled with SQS queue to receive notifications:

```bash
$ aws s3api create-bucket --bucket sauna-integration-test-bucket
```

`snowplow-sauna-test-policy.json`:

```json
{
    "Policy": "{\"Version\":\"2008-10-17\",\"Id\":\"snowplowanalytics-sauna-test-policy\",\"Statement\":[{\"Sid\":\"snowplowanalytics-sauna-queue-sid\",\"Effect\":\"Allow\",\"Principal\":{\"AWS\":\"*\"},\"Action\":\"SQS:SendMessage\",\"Resource\":\"arn:aws:sqs:us-east-1:012345678912:sauna-integration-test-queue-2\",\"Condition\":{\"ArnLike\":{\"aws:SourceArn\":\"arn:aws:s3:*:*:sauna-integration-test-bucket\"}}}]}"
}
```

```bash
$ aws sqs set-queue-attributes --queue-url https://queue.amazonaws.com/719197435995/sauna-integration-test-queue-2 --attributes file://snowplow-sauna-test-policy.json
```

`snowplow-sauna-test-notification.json`:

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


Here's an example of such Policy that can list/put/delete S3 objects and send receive notifications to AWS SQS.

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

You will need to replace `012345678912` with your AWS Account ID and `sauna-integration-test-queue` and `sauna-integration-test-bucket` with SQS Queue and S3 Bucket respectively.
