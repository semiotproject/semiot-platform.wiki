This page describeds the data model of the database which stores device events (e.g. observations, performed commands, etc.).

## Expected queries

* Get last observation by system id
* Get last observation by sensor id
* Get observations by system id and the start and end date time
* Get observations by sensor id and the start and end date time
* Get last command performed by a device with the given system id
* Get commands performed by a device with the given system id and filtered by the start and end date time

## Things to store

### Observations

Observation:
  * URI of the sensor (ssn:observedBy)
  * XSD Date Time (ssn:observationResultTime)
  * URI of the observed property (ssn:observedProperty)
  * URI of the feature of interest (ssn:featureOfInterest)

### Commands

Command:
  * URI of the system
  * XSD Date Time when command was performed
  * URI of the command type
  * Parameters:
    * URI of the parameter (semiot:forParameter)
    * Value of the parameter

## Queries

```
CREATE KEYSPACE semiot WITH replication = {
  'class': 'SimpleStrategy', 
  'replication_factor': 1
} ;
```