Html Code:

`<div class="title">`
			`{{cataloginfotitle}} <mat-icon (click)="toggleShow()" style="cursor: pointer;">`
				`{{ showobject ? 'visibility' : 'visibility_off' }}`
			`</mat-icon>`
		`</div>`
		`<ng-container *ngIf='showobject'>`
                  `......`
                `</ng-container>`
