<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**Setting up Sauna**](Setting-up-Sauna)

## Pre-requisites

You should have Java Runtime Environment 8 installed.

## Installing Sauna

You can download archive with Sauna fatjar from our Bintray [repository][download] or clone the repo from Github and craft it yourself (`sbt assembly` or whatever you prefer).

## Running Sauna

To start Sauna from the command-line, pass required option `--configurations` pointing to directory with self-describing Avro configurations:

```bash
$ ./sauna --configurations /path/to/avros
```

## Configuration

Sauna uses Self-describing Avros for configuration.
While we're referring to configuration files as to Avros, in practice you can look at them as to usual JSON.
Everywhere in this documentation if you encounter "Avro" this is always [JSON Avro Encoding][avro-json] (as opposed to binary encoding) unless otherwise stated.

Each Sauna entity is configured using Avro file with common structure:

```json
{
    "schema": "iglu:com.snowplowanalytics.sauna.entity/SomeEntity/avro/1-0-0",
    "data": {
        "enabled": true,
        "id": "MySaunaEntity",
        "parameters": {
            "configurationKey": "configurationValue"
        }
    }
}

```

All above keys except dummy `configurationKey` are required and have special meaning.

`schema` and `data` fields represent envelope for Self-describing instance.
You can read more about self-describing data in [Iglu documentation][self-describing].
Sauna now understands only instances with schemas published on [Iglu Central][iglu-central] with `com.snowplowanalytics.sauna` vendor, so you can always refer to these schemas as to source of truth for what your configuration should look like.

`id` allows sauna to internally identify running entity, such as responder or observer.
All sauna entities are modeled as akka actors and `id` will be used as actor name.
`id` must be non-empty string containing only URL-safe symbols and be unique inside whole configuration.

`enabled` simply indicates whether entity should be enabled. If value is `false` it will be just ignored, but will throw exception if content of `data` doesn't conform referenced `schema`.

`parameters` key is body of entity configuration and contains keys and values intended only for this entity.

You can have as many observer as you want, while they have different `id`s, but each type of responder and logger must have at most one enabled instance.
Filenames aren't important, each configuration can have arbitrary filename, but **must** have `.avro` or `.json` extension.


You can browse the setup guides for the available entities:

* [**OBSERVERS SETUP GUIDE**](Observers-setup-guide)
* [**RESPONDERS SETUP GUIDE**](Responders-setup-guide)
* [**LOGGERS SETUP GUIDE**](Loggers-setup-guide)


## Keeping Sauna running

Sauna is designed as a long-running server process - it needs to run constantly so that it can observe new events as they happen.

Once started, the Sauna server will stay in the foreground. You can use your standard toolkit to daemonize and supervise it.

## Troubleshooting

Sauna will fail to start if:

* There is not at least one enabled observer and one enabled responder
* Any configuration fails to validate against its accompanying Schema
* Sauna does not yet support a given observer, responder or logger
* More than one responder or logger enabled (more than one observer is ok) for each type

[download]: http://dl.bintray.com/snowplow/snowplow-generic/sauna_0.1.0.zip
[avro-json]: https://avro.apache.org/docs/1.8.1/spec.html#Encodings
[self-describing]: https://github.com/snowplow/iglu/wiki/Self-describing-JSONs
[iglu-central]: https://github.com/snowplow/iglu-central/tree/master/schemas
