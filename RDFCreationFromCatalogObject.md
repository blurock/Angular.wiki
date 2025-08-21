# RDF Creation from Catalog Object

This gives some software technical details, for example which JAVA classes and routine are used, in the generation of RDFs from catalog objects.

In the `TransactionProcess` class, the procedure `processFromTransaction` calls the code that performs the transaction. If successful, a `JsonArray` of catalog objects is created. This array is used in the call `createRDFFromObjectArray`.

## createRDFFromObjectArray

This has two arguments:
* The JsonArray of catalog objects
* The current document of the transaction

This loops over each catalog object and calls `createRDFFromObject`. The return from this procedure is boolean, true if successful and false if an error occurred. The return of the createRDFFromObjectArray is boolean where true is that all generation of RDFs went without error, false otherwise. This procedure adds information in the document. 

## createRDFFromObjectArray

The input is:
* The catalog object
* The current document of the transaction

This calls the `createRDFFromCatalogObject` in the `esblurock.info.neo4j.rdf.CreateRDFs` (in the `Neo4JUtilities` package). The result is a standard response, with the generated RDFs and a new document. If the call is successful then the return is `true`.

If the response is false, then a line is appended to the document which signifies which catalog object created the problem.

## createRDFFromCatalogObject in CreateRDFs class

There are two procedures named `createRDFFromCatalogObject`. The first is a wrapper that generates a new document. The second has the catalog object and the document to be appended to as input. 

## RDFInformation
This is the information that is extracted from the Ontology classes which are subclasses of `RDFMappingDefinition`.
* classname: This is the class of the catalog object
* predicateClass: This is the RDF classname (under `RDFMappingDefinition`).
* subjectClass: This a map where the property is the id of the subject within the RDF definition
* objectClass: This a map where the property is the id of the object within the RDF definition

Initially the `RDFInformation` is just a template, where the values are empty (created `FindRDFInClass.createBaseRDFInformation`)

During the evaluation of a catalog object instance, this template is used to create an `RDFInformation` with the values inserted
(create `FindRDFInClass.fillInValues(ListOfRDFInformation lst, JsonObject obj)` where `lst` is the initial set of `RDFOfRDFInformation` and obj is catalog object). The `RDFOfRDFInformation` would be expanded when there are multiple values are found in the catalog object. This is the job of `FindRDFInClass.fillInValues(ListOfRDFInformation lst, String id, JsonObject obj, boolean subject)` which substitutes and expands the list with the particular value(s) specified by the `id` and the boolean determines whether we are talking about the subject or object of the relation.

## ListOfRDFInformation
This contains a list of RDFInformation objects with the values of the catalog object inserted. This is created in the FindInRDFClass with the procedure: `createFullRDFForObject(JsonObject obj)`.

The `ListOfRDFInformation` can have multiple entries for the same relation (predicate). It is only in the `QueryAndProperties` that a given relation (predicate) has a list of property-value sets.


## QueryAndProperties

In Neo4J an efficient query is a template with properties left to be filled in. The `QueryAndProperties` class holds
* predicate: 
* query
* properties: This is a list of maps where each map is a set of property-value pairs.



## MapOfQueryAndProperties



