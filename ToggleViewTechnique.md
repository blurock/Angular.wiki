Html Code:
```
<div class="title">
    {{title}} 
     <mat-icon (click)="toggleShow()" style="cursor: pointer;">
              {{ showobject ? 'visibility' : 'visibility_off' }}
    </mat-icon>
</div>
<ng-container *ngIf='showobject'>
......
</ng-container>
```
Code

```
title: string;
showobject: boolean = true;

toggleShow(): void {
		this.showobject = !this.showobject;
	}
```
If the html code is initially false, it is good to use true in initial definition (or constructor) and then set to false after the view is initiated:
```
	ngAfterViewInit(): void {
		this.showobject = false;
	}
```



