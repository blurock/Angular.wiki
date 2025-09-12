# DatasetrepositoryfileComponent

This corresponds to the `ActivityRepositoryInitialReadInfo` ontology object.
1. `public getData(catalog: any)`: inserts the activity information into the catalog object.
2. public `setData(catalog: any)` This take the information from the catalog object (

Through the `FileSourceFormat` field, the catalogtypes array in `InterfaceconstantsService` is used to set:
1. `DatasetObjectType` in [DatasetSpecification](DatasetSpecification) (through `setCatalogType(catalogtype)`)
2. `DatasetCollectionObjectType`
3. `FileSourceFormat`

Note that [DatasetSpecification](DatasetSpecification) is not a ontology data structure, but the information is set directly at the top level of the catalog.

For `FileSourceFormat` in the field the label from the catalogtypes (from [InterfaceconstantsService](InterfaceconstantsService) )is displayed. The format is stored in a class value 'fileformat'. 
In 'setData' the routine this.interfaceconstants.getCatalogTypeForLabel(formatlabel) is used to retrieve the format to put in the catalog (`catalogtype.format`). In 'getData' the stored 'fileformat' is used.




