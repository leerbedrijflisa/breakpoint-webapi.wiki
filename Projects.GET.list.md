Projects GET list
====================

`GET /projects/{organizationSlug}/`

Response
--------

Field     			| Description
--------------------|----------------------------------------------------------------------------
`Slug`              | The project URL slug.
`Name` 		    	| The project title.
`Organization` 		| The organization the project belongs to.
`CurrentVersion` 	| The current version of the project.                                               													  
`Members` 		   	| The project members.                                                         									  
`Member.Role` 		| The project role of the member.
`Member.UserName` 	| The username of the project member.                                                           					  
`Member.FullName` 	| The full name of the project member.

###Example
```JSON
[
	{
		"Slug": "web_site"
		"Name": "Web Site",
		"Organization": "contoso",
		"CurrentVersion": "1",
		"Members": [
        {
            "Role": "manager",
            "UserName": "bill",
            "FullName": "Bill Gates"
        },
		{
            "Role": "developer",
            "UserName": "jake",
            "FullName": "Jake Smith"
        },
    ]
	}
]
```

Availability
------------

**Version**

1.0.0 or higher
