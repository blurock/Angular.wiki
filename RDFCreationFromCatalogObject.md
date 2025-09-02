# RDF Creation from Catalog Object

This gives some software technical details, for example which JAVA classes and routine are used, in the generation of RDFs from catalog objects.

In the `TransactionProcess` class, the procedure `processFromTransaction` calls the code that performs the transaction. If successful, a `JsonArray` of catalog objects is created. This array is used in the call `createRDFFromObjectArray` in the class `CreateRDFs`.

The general flow is `RDFQuestions.GeneralRDFQuery` -> `RDFQuestionsUtilities.RDFGeneralQuery` -> In `GeneralRDFQueryDefinition` call `searchWithProperties` -> `queryTemplate` -> `queryTemplate` -> loop through results: `extractResult`

The important classes involved in the generation procedure are:
* `esblurock.info.neo4j.rdf.CreateRDFs`: This is the top level to create and run the Cypher CREATE commands
* `esblurock.info.neo4j.rdf.JsonToCypherUtilities`: This parses the catalog object and generates the CREATE commands
* `info.esblurock.reaction.core.ontology.base.rdfs.FindRDFInClass`: This is the working routine that uses the ontology information to create the RDF CREATE command, to determine which properties are needed and to parse the catalog object for the properties.

Important structure classes holding the essential information:
* `esblurock.info.neo4j.rdfMapOfQueryAndProperties`: Maps a relation to the Cypher command and the sets of property-value pairs.
* `esblurock.info.neo4j.rdf.QueryAndProperties`: For a given relation, the Cypher command and the sets of property-value pairs.
* `info.esblurock.reaction.core.ontology.base.rdfs.RDFInformation`: A low level class having the relation name and one set of property-value pairs for the subject of the relation and one set for the object of the relation.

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

There are two procedures named `createRDFFromCatalogObject`. The first is a wrapper that generates a new document. The second has the catalog object and the document to be appended to as input. The output to this procedure is a response with the corresponding document and the array object that is returned is the list of RDF classes that were produced. The procedure itself runs all the CREATE commands to create the RDFs.

The first task of the procedure is to create the `MapOfQueryAndProperties` where the property of the map is the relation name and the value of the map is the Cypher CREATE command template and the list of sets of property-value pairs that are derived from the catalog object. Neo4J recommends using a template command rather than substituting the property values directly into the CREATE command. In addition, for a given CREATE command, there could be multiple sets of propery-value pairs (for example if the property is within a list).

The procedure creates a Cypher session transaction and then loops through all the relations, i.e. the keys of the `MapOfQueryAndProperties` object. For each relation, then the sets of property-value pairs are looped over. For each property-value set, the Cypher command is run with the Cypher template.

## JsonToCypherUtilities

The purpose of `JsonToCypherUtilities` (procedure is to `createSimpleRelation`) is to create from a given catalog object a `MapOfQueryAndProperties` structure. The `MapOfQueryAndProperties` structure is a map where the property is the RDF ontology class name and the property is a `QueryAndProperties` class which has the Neo4J Cypher CREATE template and a list of set of property substitutions derived from the catalog object. 

In this procedure, the first step is, within `FindRDFInClass` class, to derive from the catalog object  a list of RDFInformation objects. This is done by first determining the ontology type of the catalog object, determine which RDFs should be created (from the `skos:mappingRelation` within the ontology definition) and then extract the properties needed from the catalog object instance. The RDFInformation objects in the list each correspond to a set of property-value pairs and a corresponding relation (predicate). Note that some catalog objects can produce several property-value sets for a given relation. This happens when the property is with a array within the catalog object (`some` is the ontology definition).

It is the next task of `JsonToCypherUtilities` is to collect together for each relation (predicate) the property-values for that relation. This is the map `MapOfQueryAndProperties`. The property of the map is the relation and the object is a `QueryAndProperties` object which has the relation, the Neo4J Cypher template and the list of sets of property-value pairs.


## MapOfQueryAndProperties

For each relation (predicate) there is `QueryAndProperties` structure which contains the actual Neo4J Cypher CREATE statement template string and a list of sets of property-value pairs derived from the catalog object. The template has variables names for the properties (with a dollar sign prefix) and those correspond to the property in the property value pairs.

## QueryAndProperties

In Neo4J an efficient query is a template with properties left to be filled in. The `QueryAndProperties` class holds
* predicate: The name of the relation (this is the same as the property used in the `MapOfQueryAndProperties` map.
* query: This is the Cypher CREATE command for this relation
* properties: This is a list of maps where each map is a set of property-value pairs. A property is mapped to a value derived from the catalog object.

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

`extractResult(Result result, LisOfRDFDefinitions results, Element tbodyElement)`

Loop through all the properties of the result:
1. Get the `RDFPropertyDefinition` from the `LisOfRDFDefinitions` results.
2. Using the `altlabel` to get the result
3. Define `RDFpropertyDefinitionWithValue` with the class and value of the result property.
4. Add the result property to the array of property values
5. Add to the `ListOfRDFpropertyDefinitionWithValue`




