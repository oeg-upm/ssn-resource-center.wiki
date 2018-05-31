## Usage of SSN at CRTM (CONTENT UNDER CONSTRUCTION)

This page provides an example of how the SSN Ontology can be used for describing the validations that users do in the transport system of the region of Madrid with their transport card. The work described below uses the SSN Ontology, W3C Recommendation 19 October 2017, available at https://www.w3.org/TR/vocab-ssn/ 

We will focus for the time being on the Skeleton and Data parts of the SSN Ontology, which cover the main concepts that we need at this stage, namely the observations, sensor outputs, observation values, sensors, properties, and features of interest. These classes, and their corresponding properties, can be found in Figure 1 "Overview of the SOSA classes and properties (observation perspective)" and  Figure 2 "Overview of the SSN classes and properties (observation perspective)":

![Overview of the SOSA classes and properties (observation perspective)](https://www.w3.org/TR/vocab-ssn/images/SOSA-OntStructure-Actuation.png)

Figure 1 - Overview of the SOSA classes and properties (observation perspective)

![Overview of the SSN classes and properties (observation perspective)](https://www.w3.org/TR/vocab-ssn/images/SSN-OntStructure-Observation.png)

Figure 2 - Overview of the SSN classes and properties (observation perspective)

To facilitate the reading and understanding of the examples that follow, we will use the following diagram to represent the basic concepts that we will be making use of:

TO BE DONE!!!

We can now specialise this skeleton with the types of observations, sensors, properties and observation values that we have to deal with in the case of the CRTM transport card validation, something that is applicable to most of the current transport systems deployed nowadays that make use of smart transport cards.

TO BE DONE!!!

## A transport card validation example

TO BE DONE!!!

## Query examples
We have set up a [SPARQL endpoint](http://crtm.linkeddata.es/sparql) to query a data sample containing card validations and card charges from August 2013 to July 2014 (both included) for 5.800 users. The IRI of the card validations graph is http://crtm.linkeddata.es/graph/data/validaciones. The IRI of the card charges graph is http://crtm.linkeddata.es/graph/data/cargas. 

### Q01: A card validation query
This SPARQL query returns validation records. Each record includes: transport card id, validation title, validation type, validation profile, observed property, timestamp, and validation point.
**PENDIENTE DE AÑADIR FICHERO**
<https://github.com/oeg-upm/ssn-resource-center/blob/master/usage-examples/CRTM/cardValidationQueryExample.sparql>

    SELECT DISTINCT (?feature AS ?idTitulo) (?title AS ?tituloValidacion) (?type AS ?tipoValidacion) (?profile as ?perfil) (?property AS ?propiedad) (?time AS ?fecha) (?observedBy AS ?dpaypoint)
    WHERE {
        ?obs a esttp:Validacion .
        ?obs sosa:resultTime ?time .
        ?obs sosa:madeBySensor ?observedBy . 
        ?obs sosa:hasFeatureOfInterest ?feature . 
        ?obs sosa:hasResult ?obsValue .
        ?obsValue esttp:titulo ?title .
        ?obsValue esttp:perfil ?profile .
        ?obsValue esttp:tipoValidacion ?type .
        ?obs sosa:observedProperty ?property .
        FILTER(month(?time)=7 && year(?time)=2016)
    } LIMIT 100

### Q02: A card charge query
This SPARQL query returns 100 validation records for August 2013. Each record includes: transport card id, charge title, charge type, charge profile, observed property, timestamp, and charge point.
**PENDIENTE DE AÑADIR FICHERO**
<https://github.com/oeg-upm/ssn-resource-center/blob/master/usage-examples/CRTM/cardChargeQueryExample.sparql>

    SELECT DISTINCT (?feature AS ?idTitulo) (?title AS ?tituloValidacion) (?type AS ?tipoValidacion) (?profile as ?perfil) (?property AS ?propiedad) (?time AS ?fecha) (?observedBy AS ?dpaypoint)
    WHERE {
        ?obs a esttp:XXX.
        ?obs sosa:resultTime ?time .
        ?obs sosa:madeBySensor ?observedBy . 
        ?obs sosa:hasFeatureOfInterest ?feature . 
        ?obs sosa:hasResult ?obsValue .
        ?obsValue esttp:titulo ?title .
        ?obsValue esttp:perfil ?profile .
        ?obsValue esttp:tipoValidacion ?type .
        ?obs sosa:observedProperty ?property .
        FILTER(month(?time)=7 && year(?time)=2016)
    } LIMIT 100

### Q03: Characterization of all users
This SPARQL query returns the characteristics of all users such as document type, gender, birth date and address.
The graph for users is: http://crtm.linkeddata.es/graph/data/usuarios

    SELECT ?idTarjeta ?tipoDocumento ?genero ?fechaNacimiento ?localidad ?provincia ?codigoPostal ?coordenadas 
    WHERE {
        ?usuario a ttp:Usuario .
        ?usuario esttp:idTarjeta ?idTarjeta .
        ?usuario esttp:tipoDocumento ?tipoDocumento .
        ?usuario schema:gender ?genero .
        ?usuario schema:birthDate ?fechaNacimiento .
        ?usuario schema:address ?postalAddress .
        ?postalAddress schema:addressRegion ?provincia .
        ?postalAddress schema:addressLocality ?localidad .
        ?postalAddress schema:postalCode ?codigoPostal .
        ?postalAddress geosparql:hasGeometry ?geometry .
        ?geometry geosparql:asWKT ?coordenadas .
    }
