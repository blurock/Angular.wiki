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




