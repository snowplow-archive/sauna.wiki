<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**Setting up Sauna**](Setting-up-Sauna)

## Pre-requisites

Section to come.

## Installing Sauna

Section to come.

## Running Sauna

To start Sauna from the command-line, pass in three command-line arguments:

```bash
$ ./sauna-0.1.0/sauna --observers $conf/observers --responders $conf/responders --loggers $conf/loggers
```

Each of the three arguments points to a separate directory containing zero or more self-describing JSONs, where the filenames must end in `.json`:

1. `--observers` contains configurations for Sauna observers
2. `--responders` contains configurations for Sauna responders
3. `--loggers` contains configurations for Sauna's logging facilities

You can browse the setup guides for the available observers, responders and loggers here:

* [**OBSERVERS SETUP GUIDE**](Observers-setup-guide)
* [**RESPONDERS SETUP GUIDE**](Responders-setup-guide)
* [**LOGGERS SETUP GUIDE**](Loggers-setup-guide)

## Keeping Sauna running

Sauna is designed as a long-running server process - it needs to run constantly so that it can observe new events as they happen.

Once started, the Sauna server will stay in the foreground. You can use your standard toolkit to daemonize and supervise it.

## Troubleshooting

Sauna will fail to start if:

* There is not at least one enabled observer and one enabled responder
* Any configuration fails to validate against its accompanying JSON Schema
* Responders are found in the `--observer` directory, or observers in the `--logger` directory, or similar
* Sauna does not yet support a given observer, responder or logger
