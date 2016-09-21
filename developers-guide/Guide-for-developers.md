<a name="top" />

[**HOME**](Home) > [**Guide for developers**](Guide-for-developers)

## Who this guide is for

We welcome contributions to Sauna! For developers looking to hack on Sauna (possibly adding a new integration?), this guide is for you.

**If you are a data engineer looking to integrate Sauna into ETL pipelines or similar, then please check out the [[Guide for analysts]] first.**

## Sauna architecture

This guide is about 0.1.0 version.

[[/images/sauna-architecture.png]]

Sauna 0.1.0 is built on top of [Akka] [akka] [Actor model] [actor-model], representing most of the core entities as actors - independent units of computation, storing a state and connection to parent computation and optionally children.

## Settings

Sauna is configured using self-describing Avro entities.

`SaunaOptions` object contains parser which parses command-line arguments and extracts `SaunaSettings`, which in turn are immutable snapshot of configuration.

## Mediator

Sauna starts with root ["supvervisor"][supervisor] actor, called `Mediator`
This is the most stateful actor, mediating other entities and routing messages between them.
It stores a state with information about which events were sent to which entities to maintain a consistency and warn user if some events are lost (instead of just [awaiting][akka-ask] for response from responder, which can take extremely long time).

Unlike other actors, which can be crashed and immediately recovered - crash of `Mediator` should be equal to crash of whole application.
This also means `Mediator` is essentially a singleton. So far Sauna can be run only on a single machine, but in future it will be a cluster, handled by similar mediator.

`Mediator` holds references to all core entities: observers, responders and loggers. These core actors can send messages to `Mediator` by simply send it to `context.parent`.

These references are constructed depending on `SaunaSettings` object, which is single argument of `Mediator` constructor.

## Observers

Observers are actors which are source of lowest-level events.
Observer events are usually raw and not-necessary awaited by receiver, such as "file created" or "HTTP request recieved" or similar.

In future, we're planning to support huge variety of different events coming from various SaaS vendors and applications, which can have streaming/batch/signleton/etc nature. 
But currently only two "batch" events are supported: `LocalFilePublished` and `S3FilePublished`. Both can be intercepted and processed by any of `Responder`s.

Usually, when some `Observer` emitted event it bubbles up to `Mediator` and then broadcasted to all `Responder`s, which in turn can decide whether this event is something they should concern about (descrbed below) or just skip.

Observer events must contain `path` to identify underlying file or S3 object, `streamContent` to iterate content and `observer` to help `Mediator` keep track sources of currently processing events.

Observers can use some auxiliary constructs, such as dedicated threads to poll service.

## Responders

Responders are bread and butter of Sauna.
These entities contain processing logic and do most of the work.

Each responder extends `Responder[RE]` trait where `RE` is specific responder event.
Responder event is an entity, which can be extracted by specific responder from observer event (described above).
It means first step after `Responder` received broadcast message with **observer event** is to try to extract own **responder event**, using `extractEvent` method.

If extraction is successful - extracted event will be passed to `process(responderEvent: RE): Unit` method, which contains all custom logic.
`process` should be non-blocking and **must** send message inherited from `ResponderResult` when processing is finished.

## Apis

Objects in this package are designed to communicate with third-party APIs.
`Optimizely` and `Sendgrid` have implemented several necessary features.


## Loggers

Here you can find how to deliver information about received messaged somewhere. There are two types of message, structured `Manifestation` (it has several required field) and unstructured `Notification` (it is a simple wrapper over `String`).

`DynamodbLogger` can be used for structured messages, `HipchatLogger` - for unstructured, and `StdoutLogger` with `MutedLogger` - for both.


## Utils

Shares common variables (`TSVFormat`, `WSClient`) in single instance.

[akka]: http://akka.io/
[actor-model]: https://en.wikipedia.org/wiki/Actor_model
[supervisor]: http://doc.akka.io/docs/akka/snapshot/general/supervision.html#_user__The_Guardian_Actor
[akka-ask]: http://doc.akka.io/docs/akka/snapshot/scala/futures.html

