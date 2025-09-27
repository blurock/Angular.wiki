In the ontology a `Classification` component has in the `rdfs:isDefinedBy` annotation a pointer to the top level of a hierarchy of choices. Each of the choices should (minimally) have a `rdfs:label` and a `rdfs:comment` (if comment doesn't exist, the label is used). This hierarchy is used to create a menu.

In the component with the menu, the following code is needed:

1. `annoinfo: any;` The set of annotations having the `Classification` component
2. `spec = 'dataset:ClassificationComponent'`; The name of the Classification component
3. `items: NavItem[];` This is the created menu

Within the constructor, the menusetup has to be injected:
The service which creates the menu needs to be imported:

`import { ManageuserserviceService } from '../services/manageuserservice.service';`

This is put in the constructor and the `findChoices` routine is called using the `annotations` and the `spec`.
```
constructor(private menusetup: MenutreeserviceService) {
       this.items = this.menusetup.findChoices(this.annoinfo, this.speciesspec);
}
```

The `findChoices` can only be put in the constructor only if the annotations (`annoinfo`) are already defined, for example from a @Input annoinfo statement. Otherwise, it is put after the annotations are retrieved (for example with the `getCatalogAnnoations()` routine).

Within the template, the following modules are needed:
```
imports: [
	MatFormFieldModule, 
  	FormsModule,
	CommonModule, 
	ReactiveFormsModule,  
	MatInput,
	MatMenuModule,
	MenuItemComponent]
```
The menu is set up with `NavItem[]`, for example:
`transactionsitems: NavItem[];`
```
					const children: NavItem[] = [];
					const celement: NavItem = {
						displayName: alabel,
						disabled: false,
						value: type,
						children: children
					};

```

The `MenuItemComponent` is the one which creates the menu. The others are for the choices. A typical template code example looks like the following:

```
						<mat-form-field class="transactions">
							<mat-label>{{transactionslabel}}</mat-label>
							<input matInput formControlName="TransactionEventType"
								[matMenuTriggerFor]="transactionsmenu">
							<mat-hint>{{transactionshint}}</mat-hint>
						</mat-form-field>
						<mat-menu #transactionsmenu="matMenu">
						<app-menu-item #transactions [items]="transactionsitems"
							(selectionEvent)="setTransaction($event)">
						</app-menu-item>
						</mat-menu>

```
The `formControlName="TransactionEventType"` is the form of this particular example (same as that is the `setSelection` call). The label `transactionslabel` and hint `transactionshint` are set up in the component.
The `app-menu-item` is from the MenuItemComponent component. The `[matMenuTriggerFor]="transactionsmenu"` points to the `<mat-menu #transactionsmenu="matMenu">` holding the `app-menu-item`. 
The setSelection($event) is used to set the result:
```
setSelection($event: any): void {
		this.idForm.get('TransactionEventType')!.setValue($event);
	}
```
	

 