<a name="top" />

[**HOME**](Home) > [**GUIDE FOR DEVOPS**](Guide-for-devops) > [**SETTING UP SAUNA**](Setting-up-Sauna) > [**Loggers**](Loggers-setup-guide)

## Overview

Sauna is an asynchronous technology - end users trigger responder actions indirectly, via observers, and the work of a responder happens "out of band", with no direct feedback to the end user.

For this reason, it is important to configure one or more **loggers** to provide feedback to the end user on:

* Has a Sauna observer picked up my events?
* Has a Sauna responder performed an action?
* If so, was the action successful or a failure?

Message can be structured or unstructured. Logger can handle structured (DynamoDB) messages , unstructured (HipChat) or both at the same time (Stdout). If several loggers for one type are enabled, more specialized wins.

## All loggers

The available loggers which you can configure are as follows:

* [**HIPCHAT LOGGER**](HipChat-Logger-setup-guide)
* [**DYNAMODB LOGGER**](DynamoDB-Logger-setup-guide)
* [**STDOUT LOGGER**](Stdout-Logger-setup-guide)

One can configure which logger to use, changing `enabled` field in appropriate config.

If no logger will be picked, messages will be ignored.
