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
					<button mat-button class="button" (click)="setUser()">Refresh</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="fetchAccountInformation()">Fetch Info</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="displayAccountData()">Display</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="displayAccountDataChanges()">Changes</button>
				</mat-grid-tile>
				<mat-grid-tile [colspan]="2" background="lightgray">
					<button mat-button class="button" (click)="savePersonData()">{{saveuserdata}}</button>
				</mat-grid-tile>
			</mat-grid-list>
			
			<mat-divider></mat-divider>
			<div [innerHTML]="safeHtmluser"></div>
			<mat-divider></mat-divider>
`