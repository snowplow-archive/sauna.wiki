This section explains used terms meaning.

**Logger**
Takes care about logging any action. Log may be structured or not.

Currently available loggers: HipChat, DynamoDb, Stdout, Muted.

**Observer**
Observer should keep an eye on some place where new files may appear, and trigger Responders to process new files.

Currently available observers: for local file system and for Amazon S3.

**Responder**
After new file appeared, Sauna should process it somehow, that's what a Responder does.

Currently available responders: Sendgrid, Optimizely.