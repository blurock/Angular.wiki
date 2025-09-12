#Dataset

The initial form of the data is the dataset. There is a corresponding dataset object type for every database object type. A database set is made up of a set of dataset sets.

The DatasetSpecification is not an ontology object (earlier it was), but the information within the specification is at the top level of the catalog object.

## SpecificationfordatasetComponent
Location: `app/catalogobjects/specificationfordataset`


The maintainer is derived from the system.

The `CatalogObjectUniqueGenericLabel` is set by the user.

The following routine sets the `DatasetObjectType`:
`public setCatalogType(catalogtype: any)`
The `DatasetObjectType` is set externally (usually through the `InterfaceconstantsService` (`app/const/interfaceconstants.service.ts`) by the enclosing class. This type holds the dataset object type.

