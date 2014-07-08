## Usage of SSN at CRTM

This page provides an example of how the SSN Ontology can be used for describing the validations that users do in the transport system of the region of Madrid with their transport card.

We will focus for the time being on the Skeleton and Data parts of the SSN Ontology, which cover the main concepts that we need at this stage, namely the observations, sensor outputs, observation values, sensors, properties, and features of interest. These classes, and their corresponding properties, can be found in the central part of the following figure (which comes from the SSN Ontology final report):

![SSN Ontology Overview (from the SSN Ontology report)](http://www.w3.org/2005/Incubator/ssn/XGR-ssn-20110628/images/OntStructure-Overview.jpg)

To facilitate the reading and understanding of the examples that follow, we will use the following diagram to represent the basic concepts that we will be making use of:

`Include basic diagram of the SSN Ontology`

We can now specialise this skeleton with the types of observations, sensors, properties and observation values that we have to deal with in the case of the CRTM transport card validation, something that is applicable to most of the current transport systems deployed nowadays that make use of smart transport cards.

`Include specialised diagram of the transport card validation ontology`

This ontology is available at XXXXXXXXXXX

## A transport card validation example

Let us know imagine that a user with transport card number 111222333 uses his card to enter into the Metro system in Madrid on May 30th, 2002, ten seconds after 9:30am, assuming that we are using the timezone GMT+02:00, using the sensor with number 444555666.

The graphical view of the instances that would be generated of the previous ontology is provided in the following figure 

`Include instances of the SSN usage`

And the corresponding JSON-LD and RDF Turtle representations of these instances are provided in the following files: 
* JSON-LD: <https://github.com/oeg-upm/ssn-resource-center/blob/master/usage-examples/CRTM/validationExample.jsonld>
* Turtle: <https://github.com/oeg-upm/ssn-resource-center/blob/master/usage-examples/CRTM/validationExample.ttl>

And copied here for the sake of completeness:

    @prefix dc: <http://purl.org/dc/terms/> .
    @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/observacion/111222333-2002-05-30T09:30:10+02:00> a <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#CardValidationObservation>;
       dc:title "Validación de tarjeta 111222333 en 2002-05-30T09:30:10+02:00";
       <http://purl.oclc.org/NET/ssnx/ssn#featureOfInterest> <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/ttp/111222333>;
       <http://purl.oclc.org/NET/ssnx/ssn#observationResult> <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/resultadoValidacion/111222333-2002-05-30T09:30:10+02:00>;
       dc:identifier "111222333-2002-05-30T09:30:10+02:00";
       <sss:observedBy> <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/dpaypoint/444555666>;
       <sss:observedProperty> <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#entradaUsuario> .
    <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/resultadoValidacion/111222333-2002-05-30T09:30:10+02:00> a <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#CardValidationSensorOutput>;
       <http://purl.oclc.org/NET/ssnx/ssn#isProducedBy> <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/dpaypoint/444555666>;
       <http://purl.oclc.org/NET/ssnx/ssn#value> <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/resultadoValidacion/111222333-2002-05-30T09:30:10+02:00/value> .
    <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/resultadoValidacion/111222333-2002-05-30T09:30:10+02:00/value> a <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#CardValidationObservationValue>;
       <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#validationTime> "2002-05-30T09:30:10+02:00"^^xsd:dateTime;
       <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#validationType> <http://crtm.linkeddata.es/datosabiertos/kos/transporte/tipoValidacion/ant> .
    <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#entradaUsuario> a <http://purl.oclc.org/NET/ssnx/ssn#Property>;
       <http://purl.oclc.org/NET/ssnx/ssn#isPropertyOf> <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/ttp/111222333> .
    <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/dpaypoint/444555666> a <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#CardValidationSensor> .
    <http://crtm.linkeddata.es/datosabiertos/recurso/transporte/ttp/111222333> a <http://vocab.linkeddata.es/datosabiertos/def/transporte/tarjetaTransportePublico#TarjetaTransporte> .
