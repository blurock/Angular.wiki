# Angular Wiki

This Wiki is to keep track of implementation details.

The top steps of reading in a data set are the following:
1. [UploadfileinformationComponent](UploadfileinformationComponent)
2. [ViewcatalogandsavetolocalfileComponent](ViewcatalogandsavetolocalfileComponent)

Events:
1. [ChemConnectDatabaseUniqueGenericLabelSetEvent](ChemConnectDatabaseUniqueGenericLabelSetEvent): Event to generate and manipulate the ChemConnectDatabaseUniqueGenericLabelSet which keeps a list of the `UniqueGenericLabelSpecification` for the dataset. 


Techniques:
1. [ToggleViewTechnique](ToggleViewTechnique): This is the technique used to view or not view a section of output.
2. [Find Transaction](FindTransaction): The techniques and method to find a transaction
3. [MenuFromOntology](MenuFromOntology): The technique to create a menu from the ontology.
4. [ManagedatasettransactioneventobjectComponent](ManagedatasettransactioneventobjectComponent) Manage Dataset Transaction Event Object 
5. [RDFs](RDFs) RDF definitions using the ontology and Neo4J
6. [Read in Standard Dataset](ReadInStandardDataset): Read in the standard datasets: read, parse, interpret
7. [General RDF Query](GeneralRDFQuery) A general RDF query mechanism by specifying the RDF class and a set of properties.
8. [RunserviceprocessService](RunserviceprocessService) This is the angular service to run a ChemConnect background service.
9. [FirestoreEmulator](FirestoreEmulator) This is the setup used for firestore emulator (especially the exports and commands)
10. [Authorization Token at Terminal](AuthorizationTokenAtTerminal) This is just the set of commands to run a curl job with authorization
11. [Notes about google functions](NotesAboutGoogleFunctions) These are some notes about configuring and using google functions (with typescript)

Component

Important Classes:
1. [DatasetSpecification](DatasetSpecification): This is how the dataset is referenced (`SpecificationForDataset` ontology object)
2. [DatasetrepositoryfileComponent](DatasetrepositoryfileComponent) The activity info: `ActivityRepositoryInitialReadInfo`
3. [Maintainer](Maintainer) The maintainer is considered the current user of the system, it is the UID code set by the login. The maintainer cannot be inputted by the user
4. [ManagedatasetrepositoryfilestagingComponent](ManagedatasetrepositoryfilestagingComponent) Setting up reading to the repository

# Topic References and Related Publications

[Model Driven Development](ModelDrivenDevelopment) 

