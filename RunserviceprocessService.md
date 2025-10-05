# RunserviceprocessService

## Coding
The setup

```
    import { RunserviceprocessService } from '../../../services/runserviceprocess.service'
    import { Ontologyconstants } from '../../const/ontologyconstants';


     constructor( ....
		private runservice: RunserviceprocessService
		)
```
Set up data, in this case in `json`
```
                         const json: Record<string,unknown>  = {};
			json[Ontologyconstants.service] = 'FindTransactionFromOwnerAndType';
			json[this.annoinfo['dataset:CatalogObjectOwner'][this.identifier]] = this.idForm.get('CatalogObjectOwner')!.value;
			json[this.annoinfo['dataset:TransactionEventType'][this.identifier]] = this.idForm.get('TransactionEventType')!.value;
```

Run the service with the data (in `json`):
```
			this.runservice.run(json).subscribe({
				next: (responsedata: any) => {
					const success = responsedata[Ontologyconstants.successful];
					if (success == 'true') {
					    const array = responsedata[Ontologyconstants.catalogobject];
					    ...... Do something with array
					} else {
				            ........what to do if error
				        }
				}
			});
```