<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVELOPERS**](Guide-for-developers)  > [**Integration-testing**](Integration-testing)

## AWS

Amazon Web Services have first-class support in Sauna. More specifically, we support AWS S3 observer from initial release.

To run integration tests dependent on AWS S3 you may need restrictive as possible IAM Policy.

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
