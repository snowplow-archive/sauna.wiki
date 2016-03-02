<a name="top" />

[**HOME**](Home) > [**Guide for developers**](Guide-for-developers)

## Who this guide is for

We welcome contributions to Sauna! For developers looking to hack on Sauna (possibly adding a new integration?), this guide is for you.

**If you are a data engineer looking to integrate Sauna into ETL pipelines or similar, then please check out the [[Guide for analysts]] first.**

## Sauna architecture

This guide is about 0.1.0 version.

## Actors
Each processing is done in two actors, `SingletonActor` and `UbiquitousActor`. First one is supposed to run on exactly one node, whereas last - on each node. Both actors are inherited from `CommonActor`, that defines useful things like apis, loggers, configs and responders.

Note that these actors don't accept messages, they activate observers and bind responders when started.

## Apis
Objects in this package are designed to communicate with third-party apis. `Optimizely` and `Sendgrid` have implemented several necessary features.

## Config
This package contains all stuff about reading and evaluating configuration files. Properties are read from (possible several) files, and their values are merged in single `Config`. 

Note that non-deterministic behavior (in case of overlapping properties, first appropriate wins) is a required feature, useful for splitting configuration files.

## Loggers
Here you can find how to deliver information about received messaged somewhere. There are two types of message, structured `Manifestation` (it has several required field) and unstructured `Notification` (it is a simple wrapper over `String`).

`DynamodbLogger` can be used for structured messages, `HipchatLogger` - for unstructured, and `StdoutLogger` with `MutedLogger` - for both.

## Observers
Observer should keep an eye on some place where new files may appear. `Observer` is a trait that extends `Thread`, and it's implementations, `LocalObserver` and `S3Observer`, override `run` method to get events from different sources.

## Responders

After new file appeared, Sauna should process it somehow, and `Responder` does that. Any message from `Observer` is wrapped in `FileAppeared` (it has `filePath` and `InputStream` fields), and, if `filePath` matches `Responder.pathPattern`, `Responder` will start processing. Inheritors are: `DCPDatasource`, `TargetingList` and `Recipients`, each implements a single Sauna's processing feature.

## Utils

Shares common variables (`TSVFormat`, `WSClient`) in single instance.