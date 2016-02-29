<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**Setting up Sauna**](Setting-up-Sauna)

## Pre-requisites

You should have Java Runtime Environment 8 installed.

## Installing Sauna

You can get `sauna.jar` from [releases](todo) page or clone the repo and craft it yourself (`sbt assembly` or whatever you prefer).

## Running Sauna

To start Sauna from the command-line, pass in three command-line arguments:

```bash
$ java -jar sauna.jar --observers $conf/observers --responders $conf/responders --loggers $conf/loggers port
```

Each of first three arguments points to a directory containing self-describing JSONs, where the filenames must end in `.json`:

1. `--observers` contains configurations for Sauna observers
2. `--responders` contains configurations for Sauna responders
3. `--loggers` contains configurations for Sauna's logging facilities
4. `port` on which port should Sauna node run. Note that for first node you should use `2551`, because it is defined as a [seed node](http://doc.akka.io/docs/akka/2.4.1/scala/cluster-usage.html#Joining_to_Seed_Nodes). You can also change default configuration to fit your needs.

You can browse the setup guides for the available observers, responders and loggers here:

* [**OBSERVERS SETUP GUIDE**](Observers-setup-guide)
* [**RESPONDERS SETUP GUIDE**](Responders-setup-guide)
* [**LOGGERS SETUP GUIDE**](Loggers-setup-guide)

## Example

## Running Sauna on a single instance
In first terminal, type `java -jar sauna.jar --observers $conf/observers --responders $conf/responders --loggers $conf/loggers 2551`. 

Here `2551` is port for [seed nodes](http://doc.akka.io/docs/akka/snapshot/scala/cluster-usage.html#Joining_to_Seed_Nodes), defined in `application.conf`.

## Running Sauna in distributed fashion
In second terminal, type `java -jar sauna.jar --observers $conf/observers --responders $conf/responders --loggers $conf/loggers 2552` (here `2552` is random port). If you want to run from another machine, you might want to change `hostname` value in `application.conf` (default is `127.0.0.1`).

Now Sauna will have two running nodes. As for default configuration and for this example, events from S3 observer will be processed on only one node, and events from Local observer will be processed on each node (e.g. duplicated, if both nodes are on same machine).

## Keeping Sauna running

Sauna is designed as a long-running server process - it needs to run constantly so that it can observe new events as they happen.

Once started, the Sauna server will stay in the foreground. You can use your standard toolkit to daemonize and supervise it.

## Troubleshooting

Sauna will fail to start if:

* There is not at least one enabled observer and one enabled responder
* Any configuration fails to validate against its accompanying JSON Schema
* Responders are found in the `--observer` directory, or observers in the `--logger` directory, or similar
* Sauna does not yet support a given observer, responder or logger
