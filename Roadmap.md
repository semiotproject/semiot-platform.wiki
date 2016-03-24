# Roadmap

## v1.0.0

As a user I want to be able to:

1. ...see the list of devices managed by the platform.
    1. ...see their status (offline or online)
1. ...filter the list of devices by keywords found in their names.
1. ...open a page of a particular device from the list and see more details about it.
1. ...open a chart with historical observations of a device.
1. ...load a driver for new type of devices and run it with the default settings.
1. ...configure a driver, by ...
    1. ...providing connection settings, e.g. a port where to listen the device's observations

## [v1.0.5](https://github.com/semiotproject/semiot-platform/milestones/SemIoT%20Platform%201.0.5)

1. An optional removal of all data (device metadata & observations) when a device driver is removed.
1. Upgrade OpenTSDB up to 2.2.0.
1. Multiple configurations for a device driver.
1. Upgrade Jena up to 3.0.0.
1. Remove the online/offline status from the Explorer.

## v1.1.x (by May 30th)

1. ~~Replace the connected/disconnected status to the status of last data collection.~~
1. Linked Data Interface
1. Basic username/password access with two roles: admin and user.
    1. A user has only "read" access.
    1. A user doesn't have access to the configuration page.
1. API to get device observations/events
    1. Streaming data over WAMP
    1. Select observations by datetime range
1. Support of devices with actuators
    1. API to execute a command on an actuator
    1. Ontology for describing actuators
    1. In device drivers
1. Support dynamic states of a device, e.g. machine tool with fixed number of states
    1. API to change such states. _What's difference from actuators?_
    1. Descriptions of the states
1. Basic access control for the WAMP endpoint
    1. Integrated with the Platform's security mechanism
1. Driver Repository where to publish drivers
    1. A web application
    1. Catalog of existing drivers
    1. Basic keyword search over the drivers' names
1. ~~SemDesc for generating RDF descriptions~~ initial viable version is available on http://semdesc.semiot.ru
    1. ~~Change the logic of the instance description generation~~
1. Allow a device driver to listen on any free port. Currently it's restricted by Docker.