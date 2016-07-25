## Future plans

_(sorted by priority)_

1. SemIoT Device SDK
  1. CoAP library with the subscriptions support
  1. Description of configuration parameters with JSON-LD
1. Mobile app to configure devices using SemIoT Device SDK
1. [#182](https://github.com/semiotproject/semiot-platform/issues/182) API to discover labels for RDF resources
1. Multilingual UI for the Platform (Russian, English)
1. Update the device metadata. I.e. add/remove triples about a given device
1. [#213](https://github.com/semiotproject/semiot-platform/issues/213) Change the way the platform is configured. The configuration should be done through a single file (.properties) at startup time.
1. Allow a device driver to listen on any free port. Currently it's restricted by Docker

## v0.1.0-rc.7

1. Support of devices with processes and commands
    1. API to execute a command on a device
    1. Ontology for describing processes, commands and etc.
    1. In device drivers
    1. In Explorer
1. Move the Fuseki out of the Device Proxy Service image to a separate one
1. Research a possibility to minimize the size of the images
1. HTTPS/WSS enabled by default
1. Fixing performance bottlenecks
1. Simulators to test scalability of the platform

## [v1.0.6](https://github.com/semiotproject/semiot-platform/milestones/SemIoT%20Platform%201.0.6)

1. Linked Data Interface [#133](https://github.com/semiotproject/semiot-platform/issues/133)
1. [Material design](https://en.wikipedia.org/wiki/Material_Design) for the Explorer and the Configuration pages [#146](https://github.com/semiotproject/semiot-platform/issues/146)
1. Basic access control for the WAMP endpoint [#144](https://github.com/semiotproject/semiot-platform/issues/144)
    1. Integrated with the Platform's security mechanism
    1. Any authorized client has access to all topics
1. Replace OpenTSDB by Apache Cassandra 3.3 [#147](https://github.com/semiotproject/semiot-platform/issues/147)
1. Implement driver for Mercury 270 [#148](https://github.com/semiotproject/semiot-platform/issues/148)
1. Migrate the Explorer to use the REST API instead of the direct access to internal resources

## [v1.0.5](https://github.com/semiotproject/semiot-platform/milestones/SemIoT%20Platform%201.0.5)

1. An optional removal of all data (device metadata & observations) when a device driver is removed.
1. Upgrade OpenTSDB up to 2.2.0.
1. Multiple configurations for a device driver.
1. Upgrade Jena up to 3.0.0.
1. Remove the online/offline status from the Explorer.
1. Replace the connected/disconnected status to the status of last data collection.
1. Basic username/password access with two roles: admin and user.
    1. A user has only "read" access.
    1. A user doesn't have access to the configuration page.
1. API to get device observations/events
    1. Streaming data over WAMP
    1. Select observations by datetime range
1. SemDesc for generating RDF descriptions initial viable version is available on http://semdesc.semiot.ru
    1. Change the logic of the instance description generation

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