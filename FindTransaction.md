This describes the automation of finding a specific transaction. 

Every transaction can be found in the ontology under `Event-> TransactionEvent`.

A given transaction has several expected elements in its definition:
1. `dcterms:source`: This is the Activity (subclass of `ActivityInformationRecord`) structure describing the input needed to perform the transaction. 
2. `dcat:catalog`: This is the data structure that is created by the transaction. The transaction usually produces an array of these structures.

The transaction object itself is the `TransactionEventObject` and all transactions are in the hierarchy denoted by the following:
1. 'transaction': Fixed label
2. `CatalogObjectOwner`: The user that created the transaction
3. `TransactionEventType`: The transaction event name.

The records and components of the transaction that are used to find a specific transaction are:
1. `TransactionEventType`: This is transaction type that is being searched for. In the `TransactionEventObject` object this is found in the `ShortTransactionDescription`->`TransactionEventType`.
2. `SimpleCatalogObject`: This is the catalog object that is created by the transaction and is found in the transaction definition under `dcat:catalog`
3. `CatalogObjectOwner`: This is the owner of the transaction. Often this is equivalent to the `CatalogDataObjectMaintainer` used, for example in the transactions dealing with datasets or dataset collections.
4. `ActivityInformationRecord`: This has the rest of the information that could isolate the specific transaction.

For the most part, the transaction hierarchy should reduce the possibilities enough to give the user a reasonable number of choices. 
