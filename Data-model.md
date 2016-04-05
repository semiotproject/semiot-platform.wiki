This page describeds the data model of the database which stores device events (e.g. observations, performed commands, etc.).

## Expected queries

* Get last observations by system id
* Get last observations by sensor id
* Get observations by system id and the start and end date time
* Get observations by sensor id and the start and end date time
* Get last command performed by a device with the given system id
* Get commands performed by a device with the given system id and filtered by the start and end date time

## Things to store

### Observations

Observation:
  * ID of the sensor (extracted from ssn:observedBy)
  * ID of the system (extracted from the topic name)
  * XSD Date Time (ssn:observationResultTime)
  * URI of the observed property (ssn:observedProperty)
  * URI of the feature of interest (ssn:featureOfInterest)
  * Observation value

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
CREATE KEYSPACE IF NOT EXISTS semiot WITH replication = {
  'class': 'SimpleStrategy', 
  'replication_factor': 1
} ;
```
### Observations
```
CREATE TABLE IF NOT EXISTS observation (
  sensor_id text,
  system_id text,
  event_time timestamp,
  property text,
  feature_of_interest text,
  observation_value text,
  PRIMARY KEY ((system_id,sensor_id),event_time)
)
WITH CLUSTERING ORDER BY (event_time DESC);
```

### Commands
```
CREATE TYPE IF NOT EXISTS command_parameter (
  for_parameter text,
  value text
);
```

```
CREATE TYPE IF NOT EXISTS command_property (
  property text,
  value text,
  datatype text
);
```

```
CREATE TABLE IF NOT EXISTS command (
  system_id text,
  event_time timestamp,
  command_type text,
  command_properties list<frozen <command_property>>,
  command_parameters list<frozen <command_parameter>>,
  PRIMARY KEY(system_id, event_time)
);
```