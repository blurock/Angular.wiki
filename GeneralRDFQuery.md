# Generalized RDF Query

This is the mechanism to take a RDF class specification and a set of properties (that are in the subject and object in the class) and perform a query using those properties. The properties of the subject and object that are not in the original input properties are given as output.

This generalized query is the basis of the `RDFGeneralQueryTemplates` under the `RDFService` base (under `prov:SoftwareAgent`). 

## Input and Output
### Input: `RDFGeneralQuery` ontology class

The input to the generalized query consists of two properties (as specified in `RDFGeneralQuery`):
1. `RDFRelationClassName`: This specifies which RDF class relation is to be used.
2. `SetOfPropertyValueQueryPairs`: Of the properties of the subject and object of the RDF class, these are the ones that are specified. One required element of the properties is 'CatalogObjectOwner'.

### Output: `RDFGeneralQueryResult`

The result of the query is essentially the values remaining properties that were not specified in the input:
1. `RDFRelationClassName`: This specifies which RDF class relation is to be used.
2. `SetOfPropertyValueQueryPairs`: Of the properties of the subject and object of the RDF class, these are the ones that are specified.
3. Array of `RDFGeneralQueryResultRow`: Each `RDFGeneralQueryResultRow` has one set of results from the query (there can be several rows).
4. `RDFPropertyDefinition`: This is the specification of the properties that were found in the result

### `RDFPropertyDefinition`

Each `RDFPropertyDefinition` has the specitication of the result property with the following information. This information is used by, for example, the interface to specify and label the result property:
1. `CatalogObjectType`: The ontology class of the result property
2. `DescriptionAbstract`: This is 'comment' annotation of the property
3. `DescriptionTitle`': This is the 'label' annotation of the property.

### `RDFGeneralQueryResultRow`

The results of the query is essentially a matrix of values. Where each row is a given set of properties.
This represents the results in two ways:
1. An array of values in the order of the `RDFPropertyDefinition` array. This is a row of values in the matrix of results, could be useful in building a table in the interface.
2. Within the JSON object, the values are specified by the properties identity ID. This is used when specific values are to be isolated and used.

## The structure of a generalized RDF call

In the `RDFQuestions` JAVA enumeration class (which reflects the `RDFQuestions` `prov:SoftwareAgent` in the ontology), the `GeneralRDFQuery` element in the enumeration is called. Within the `execute` method, the `RDFGeneralQuery` static method of the RDFQuestionsUtilities class is called using the input. The result will be a standard response.
