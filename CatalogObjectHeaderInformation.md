# Catalog Object Header Information

At the top of each catalog object are five buttons:
1. **Refresh**: This restores the data to its original state. This can be used to actually reset the object, or, if the interface does not sync with the reading of the data, to present the data
2. **Fetch Info**: This is meant to read in a file from the file system to fetch the catalog object information 
3. **Display**: This reads the current state of the interface and presents the JSON object representation. An option appears to actually save the information to a file. This file can be read in using the 'Fetch Info' button.
4. Changes: This creates a JSON which represents the changes made to the catalog object through the interface and the original form of the object.
5. Save: This saves the interface changes to the database. This calls a transaction which registers the changes.

Typical source code representing these buttons is as follows:

			`			<mat-grid-list cols="10" rowHeight="100px">
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="setData()">{{refresh}}</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="fetchInformation()">{{fetchinfo}}</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="displayData()">{{displayinfo}}</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="displayDataChanges()">{{changeinfo}}</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="savePersonData()">{{saveinfo}}</button>
				</mat-grid-tile>
			</mat-grid-list>
			
			<mat-divider></mat-divider>
			<div [innerHTML]="safeHtmluser"></div>
			<mat-divider></mat-divider>
`

In the xxx component, the constants representing the button headings are stored:

```refresh = 'Refresh Information';
  fetchinfo = 'Fetch Information';
  displayinfo = 'Display Information';
  changeinfo = 'Change Information';
  saveinfo = 'Save Information';
```

In the catalog object code the `UserinterfaceconstantsService` component service is used to define the constants:

`import { UserinterfaceconstantsService } from '../../const/userinterfaceconstants.service';`

Each constant is represented a component variable:
```
        refresh: string;
	fetchinfo: string;
	displayinfo: string;
	changeinfo: string;
	saveinfo: string;
```


Which is initialized in the constructor:
```
 	constructor(private constants: UserinterfaceconstantsService) {
		this.refresh = this.constants.refresh;
		this.fetchinfo = this.constants.fetchinfo;
		this.displayinfo = this.constants.displayinfo;
		this.changeinfo = this.constants.changeinfo;
		this.saveinfo = this.constants.saveinfo;
                }
```


## Refresh
The refresh button uses the `setObjectData()` to grab the data from the stored original source. This could be, for example, in component variable, call to the background or even a session variable. This function gets the appropriate catalog data and this uses the standard `setData(catalog: any)` of all catalog objects.

## Fetch Info
The button calls a function, in this example the `fetchInformation()` function which uses the [FetchcatalogobjectComponent](FetchcatalogobjectComponent) component read in the data from a file. Given that `annoinfo` is the annotation ontology information for the object and the `catalogtype` is the type of the catalog object, a typical code snippet could be:

```
	fetchInformation() {
		const dialogRef = this.dialog.open(FetchcatalogobjectComponent, {
			data: { annoinfo: anno, maintainer: '', fromdatabase: false, catalogtype: catalogtype },
		});

		dialogRef.afterClosed().subscribe(result => {
			if (result != null) {
				const success = result['dataset:servicesuccessful'];
				if (success == 'true') {
					const data = result['dataset:simpcatobj'];
					this.setData(data);
				} else {
					alert(this.readinfailed + catalogtype);
				}
			} else {
				alert(this.readincanceled);
			}

		});
	}
```

## Display Information

The Display button calls a routine, for example, `displayData()` that uses the `ViewandlocalfilesavecatalogobjectService` display a JSON version of the interface object.

The `ViewandlocalfilesavecatalogobjectService` is imported using the command:

`import { ViewandlocalfilesavecatalogobjectService } from '../../services/data/viewandlocalfilesavecatalogobject.service';`

The `ViewandlocalfilesavecatalogobjectService` is made available by placing it in the constructor:

`private display: ViewandlocalfilesavecatalogobjectService,`

A typical `displayData()` looks like the following, where `nameroot` is the generic root name of a file if the interface is used to generate file and `title` is the title that appears in the popup window:

```
	displayData() {
		const catalog: Record<string, any> = {};
		this.getData(catalog);
		this.display.openDialog(catalog, this.nameroot, this.title);
	}
```

## Change Information

The Change button calls a routine, for example, `displayDataChanges()` that uses the [ViewandlocalfilesavecatalogobjectService](ViewandlocalfilesavecatalogobjectService) display a JSON version of the changes between the original catalog object and those changes through the interface.

The `ViewandlocalfilesavecatalogobjectService` is imported using the command:

`import { ViewandlocalfilesavecatalogobjectService } from '../../services/data/viewandlocalfilesavecatalogobject.service';`

The `ViewandlocalfilesavecatalogobjectService` is made available by placing it in the constructor:

`private display: ViewandlocalfilesavecatalogobjectService,`

A typical `displayDataChanges()` looks like the following, where `nameroot` is the generic root name of a file if the interface is used to generate file, `title` is the title that appears in the popup window and `original` is the original catalog object before changes in the interface:

```
	displayDataChanges() {
		const catalog: Record<string, any> = {};
		this.getData(catalog);
		const root = this.nameroot + "Changes";
		const title = this.title + " Changes";
		this.display.displayDifference(catalog, this.original, root, title);
	}
```
## Save Information

The Save button calls a routine, for example `saveData()`, that essentially sets up a  dialog [`SavecatalogdataobjectdialogComponent`](SavecatalogdataobjectdialogComponent) where the transaction (`CatalogModificationEvent`) is run to change the catalog object in the database and making note of the differences. 

The `SavecatalogdataobjectdialogComponent` is imported with (for example):

`import { SavecatalogdataobjectdialogComponent } from '../../dialog/savecatalogdataobjectdialog/savecatalogdataobjectdialog.component';

To open this dialog, the `MatDialog` module is needed:

`import { MatDialog } from '@angular/material/dialog';`

and `MatDialog` must be made available in the constructor:

`public dialog: MatDialog,`

The routine `saveData()` opens the dialog and processes the result. The inputs needed are `original`, the catalog object before changes in the interface took place and `saveanno`, the annotations associated with the `dataset:ActivityCatalogObjectModification` component.

```
	saveData(): void {
		const catalog: Record<string, any> = {};
		this.getData(catalog);

		const dialogRef = this.dialog.open(SavecatalogdataobjectdialogComponent, {
			data: {
				catalog: original,
				newcatalog: catalog,
				annotations: this.saveanno,
				transactiontype: 'dataset:CatalogModificationEvent'
			}
		});


		dialogRef.afterClosed().subscribe(result => {
			this.safeHtmlperson = this.sanitizer.bypassSecurityTrustHtml(result[Ontologyconstants.message]);
		});


	}
```


## Summary

### Imports

```
import { CommonModule } from '@angular/common';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatDialog } from '@angular/material/dialog';
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';
import { MatDividerModule } from '@angular/material/divider';

import { ViewandlocalfilesavecatalogobjectService } from '../../services/data/viewandlocalfilesavecatalogobject.service';
import { FetchcatalogobjectComponent } from '../../dialog/fetchcatalogobject/fetchcatalogobject.component';
import { SavecatalogdataobjectdialogComponent } from '../../dialog/savecatalogdataobjectdialog/savecatalogdataobjectdialog.component';
import { Ontologyconstants } from '../../const/ontologyconstants';
import { UserinterfaceconstantsService } from '../../const/userinterfaceconstants.service';
```

### Constants

	refresh: string;
	fetchinfo: string;
	displayinfo: string;
	changeinfo: string;
	saveinfo: string;

	displayaccount = "User Account Data";
	accountfilenameroot = "UserAccount";
	displayperson = "User Data";
	nameroot = "NameRoot";
	saveanno: Record<any, unknown> = {};
	original: Record<any, unknown> = {};



