# As a service:

Location:
`/app/services/data/viewandlocalfilesavecatalogobject.service.ts`

Set up:

`constructor(private display: ViewandlocalfilesavecatalogobjectService) {}`

Typical use

	`displayPersonData() {
		const catalog: Record<string, any> = {};
		this.person.getData(catalog);
		this.display.openDialog(catalog,this.accountfilename,this.displayaccount);
	}'


# As a Dialog

Location: 
`app/dialog/viewcatalogandsavetolocalfile/viewcatalogandsavetolocalfile.component.ts`

Typical Setup:

`import { MatDialog, MatDialogConfig } from` `'@angular/material/dialog';`

`constructor(public dialog: MatDialog) {}`

Typical Usage:


          `displayCatalogInfo(): void {`
		`const activity = {};`
		`this.getData(activity);`
		`const dialogConfig = new MatDialogConfig();`

		`dialogConfig.disableClose = false;`
		`dialogConfig.autoFocus = true;`

		`dialogConfig.data = {`
			`filename: this.filedefaultname,`
			`dataimage: activity`
		`};`

		`const myDialogRef = this.dialog.open(ViewcatalogandsavetolocalfileComponent, dialogConfig);`

		`myDialogRef.afterClosed().subscribe(result => {`
		`});`
	`}`