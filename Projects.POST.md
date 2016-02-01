Projects POST
================

`POST /projects/{organizationSlug}`

Request
-------
Field     			| Description											  | Required/Unrequired | Allowed values
--------------------|---------------------------------------------------------|---------------------|---------------
`name` 		    	| The project title.                                      | Required 			| text
`projectManager`	| The username of the project manager.                    | Required 			| text
`currentVersion`    | The current version of the project.                     | Required 			| text
`members` 		   	| The project members.                                    | Required 			| text
`member.role` 		| The project role of the member as defined in 'groups'   | Required 			| manager, developer, tester
`member.userName` 	| The username of the project member                      | Required 			| text
`member.fullName` 	| The full name of the project member                     | Required 			| text

###Example
```JSON
{
    "name": "Web Site",
    "organization": "contoso",
    "projectManager": "bill",
    "currentVersion": "1",
    "members": [
        {
            "role": "manager",
            "userName": "bill",
            "fullName": "Bill Gates"
        },
		{
            "role": "developer",
            "userName": "jake",
            "fullName": "Jake Smith"
        },
    ]
}
```

Response
--------

Field     			| Description
--------------------|----------------------------------------------------------------------------
`slug`              | The project URL slug.
`name` 		    	| The project title.
`organization` 		| The organization the project belongs to.
`currentVersion`	| The current version of the project.
`members` 		   	| The project members.
`member.role` 		| The project role of the member.
`member.userName` 	| The username of the project member.
`member.fullName` 	| The full name of the project member.

###Example
```JSON
{
	"slug": "web_site"
	"name": "Web Site",
	"organization": "contoso",
	"currentVersion": "1",
	"members": [
		{
			"role": "manager",
			"userName": "bill",
			"fullName": "Bill Gates"
		},
		{
			"role": "developer",
			"userName": "jake",
			"fullName": "Jake Smith"
		},
	]
}
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher
