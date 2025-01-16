# Maintainer

The maintainer is considered the current user of the system, it is the UID code set by the login. The maintainer cannot be inputted by the user.

## Deriving the maintainer information from the system:

The class to find out from the system is the `ManageuserserviceService` (location: `services/manageuserservice.service`)

The field within the class:

`maintainer: string;`

In the constructor, one of the arguments:
`private manageuser: ManageuserserviceService`

and the code to generate the 
	`	this.manageuser.determineMaintainer().subscribe(result => {`
			`if (result != null) {`
				`this.maintainer = result;`
			`} else {`
				`alert(this.manageuser.errormaintainer);`
			`}`
		`});`
