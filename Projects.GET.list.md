Projects GET list
====================

`GET /projects/{organizationSlug}/`

Response
--------

Field     			| Description
--------------------|----------------------------------------------------------------------------
`number`            | The project number
`slug`              | The project URL slug.
`name` 		    	| The project title.
`organization` 		| The organization the project belongs to.
`currentVersion` 	| The current version of the project.
`members` 		   	| The project members.
`member.Role` 		| The project role of the member.
`member.UserName` 	| The username of the project member.
`member.FullName` 	| The full name of the project member.

###Example
```JSON
[
	{
    	"number": "1"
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
]
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher
