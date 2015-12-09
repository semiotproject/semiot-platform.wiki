# URL Schema

## `^/$`

On a request issued with `text/html` accept header you get HTML of a single-page web application. In the rest of the cases you get response in JSON-LD describing the [entrypoint](#vocabentrypoint) of the API.

## `^/config$`

This path serves HTML pages providing a single-page web application for configuring the platform. Such as domain name, drivers, etc.

## `^/config/.+`

The matching paths serve an API for managing ((un)install,configure, etc.) drivers and platform-specific settings. 

## `^/.+`

The other paths doesn't have any special meaning.

# Description of API

> NOTE:
> * The names of the sections are named according to the classes and properties defined by Hydra vocabulary (`hydra`) and others. The `vocab` prefix refers to `http://semiot.platform/api/vocab#` describing concepts defined by SemIoT Platform.
> * Hereafter `http://semiot.platform` will be used instead of the real URL of SemIoT Platform.

## hydra:ApiDocumentation

To retrieve the API documentation powered by Hydra, two HTTP requests should be executed as described [here](http://www.hydra-cg.com/spec/latest/core/#discovering-a-hydra-powered-web-api).

```json
{
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "vocab": "http://semiot.platform/api/vocab#"
  },
  "@id": "http://semiot.platform/api/doc",
  "@type": "hydra:ApiDocumentation",
  "hydra:entrypoint": "http://semiot.platform/api/"
}
```

## vocab:Entrypoint

The `hydra:ApiDocumentation` points to `vocab:Entrypoint` with `hydra:endpoint`.

```json
{
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "vocab": "http://semiot.platform/api/vocab#"
  },
  "@id": "http://semiot.platform/api",
  "@type": "vocab:EntryPoint",
  "vocab:EntryPoint/systems": "http://semiot.platform/api/systems/list"
}
```

# Requirements

The user should be able to ...
* get the list of systems
* get the list of sensors
* subscribe to observations from a particular system
* ... sensor
* query the last observation of a particular system
* ... sensor
* query all observations of a particular system...
    * with given date and time range
    * property
* query all observations of a particular sensor...
    * with given date and time range
    * property
* execute SPARQL queries
* execute Triple Pattern Fragments queries
    * ... with geo-coordinates (?)