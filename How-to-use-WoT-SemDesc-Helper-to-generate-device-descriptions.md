[WoT SemDesc Helper](http://semdesc.semiot.ru/) is web-based tool with multiple purposes; it allows us, at first, to create generic device descriptions and store them centrally and accessible within [public SPARQL endpoint](http://semdesc.semiot.ru/fuseki/default), and second - to create particular device instances' and its' observations descriptions, that can be used inside of SemIoT Driver as templates.
On the instance page, you should fill in some fields - placeholders in result template in string substitution notation (e. g. if you fill `id` placeholder with `placeholder.id`, result template will contain `${placeholder.id}` - string substitution for variable `placeholder.id` in common programming languages, such as Java or JavaScript) - so this templates can be used to generate descriptions for each of real device inside of driver. Here are all using keys and its' transcriptions:
 * `prefix` - common namespace for all generating triples
 * `id` - identifiers of device instanses
 * `timestamp` - unique tail for each of device observations. Combining with `id` gives us unique observation identifier.
 * `value` and `datetime` - placeholders for observation result and observation time respectively
 * `location` - optional composite placeholder; if you devices are geographically-defined, fill this, for example, with `device.location`, and `device.location.latitude` with `device.location.longitude` will appear in template.

Example of generated templates: 

Device description template:
```
<${placeholder.prefix}/${placeholder.id}> a ssn:System, proto:Individual ;
    proto:hasPrototype <http://semdesc.semiot.ru/model/6dbe4612-39dd-48d4-9bb5-663218575561> ;
    dcterms:identifier "${placeholder.id}"^^xsd:string .
    
<${placeholder.prefix}/${placeholder.id}>  geo:location [
    a geo:Point ;
    geo:lat "${placeholder.location.latitude}"^^xsd:string ;
        geo:long "${placeholder.location.longitude}"^^xsd:string ;
        geo:alt "${placeholder.location.altitude}"^^xsd:string
    ] .
        
<${placeholder.prefix}/${placeholder.id}> ssn:hasSubSystem <http://semdesc.semiot.ru/model/046b0181-bb31-4bd7-8f77-4314a4978114-${placeholder.id}> .

<http://semdesc.semiot.ru/model/046b0181-bb31-4bd7-8f77-4314a4978114-${placeholder.id}>
    a ssn:SensingDevice, proto:Individual ;
    proto:hasPrototype <http://semdesc.semiot.ru/model/046b0181-bb31-4bd7-8f77-4314a4978114> ;
    dcterms:identifier "${placeholder.id}-http://semdesc.semiot.ru/model/046b0181-bb31-4bd7-8f77-4314a4978114"^^xsd:string .
        
<${placeholder.prefix}/${placeholder.id}> ssn:hasSubSystem <http://semdesc.semiot.ru/model/b33f775d-d312-4c3d-a877-95a17e24193b-${placeholder.id}> .

<http://semdesc.semiot.ru/model/b33f775d-d312-4c3d-a877-95a17e24193b-${placeholder.id}>
    a ssn:SensingDevice, proto:Individual ;
    proto:hasPrototype <http://semdesc.semiot.ru/model/b33f775d-d312-4c3d-a877-95a17e24193b> ;
    dcterms:identifier "${placeholder.id}-http://semdesc.semiot.ru/model/b33f775d-d312-4c3d-a877-95a17e24193b"^^xsd:string .
        
<${placeholder.prefix}/${placeholder.id}> ssn:hasSubSystem <http://semdesc.semiot.ru/model/8a1ca480-8541-4504-8abb-e27fb1d16ebe-${placeholder.id}> .

<http://semdesc.semiot.ru/model/8a1ca480-8541-4504-8abb-e27fb1d16ebe-${placeholder.id}>
    a ssn:SensingDevice, proto:Individual ;
    proto:hasPrototype <http://semdesc.semiot.ru/model/8a1ca480-8541-4504-8abb-e27fb1d16ebe> ;
    dcterms:identifier "${placeholder.id}-http://semdesc.semiot.ru/model/8a1ca480-8541-4504-8abb-e27fb1d16ebe"^^xsd:string .
        
<${placeholder.prefix}/${placeholder.id}> ssn:hasSubSystem <http://semdesc.semiot.ru/model/d7618cbd-4b32-459b-8cc1-7e0441bc6d3c-${placeholder.id}> .

<http://semdesc.semiot.ru/model/d7618cbd-4b32-459b-8cc1-7e0441bc6d3c-${placeholder.id}>
    a ssn:SensingDevice, proto:Individual ;
    proto:hasPrototype <http://semdesc.semiot.ru/model/d7618cbd-4b32-459b-8cc1-7e0441bc6d3c> ;
    dcterms:identifier "${placeholder.id}-http://semdesc.semiot.ru/model/d7618cbd-4b32-459b-8cc1-7e0441bc6d3c"^^xsd:string .
```

Observation template:
```
<http://semdesc.semiot.ru/model/046b0181-bb31-4bd7-8f77-4314a4978114-${placeholder.id}-${placeholder.timestamp}> a ssn:Observation ;
    ssn:observedProperty <http://qudt.org/vocab/quantity#MicrobialFormation> ;
    ssn:observedBy <http://semdesc.semiot.ru/model/046b0181-bb31-4bd7-8f77-4314a4978114-${placeholder.id}> ;
    ssn:observationResultTime "${placeholder.datetime}"^^xsd:dateTime ;
    ssn:observationResult [
        a ssn:SensorOutput ;
        ssn:isProducedBy <http://semdesc.semiot.ru/model/046b0181-bb31-4bd7-8f77-4314a4978114-${placeholder.id}> ;
        ssn:hasValue [
            a qudt:QuantityValue ;
            qudt:quantityValue "${placeholder.value}"^^xsd:double
        ]
    ] .
```