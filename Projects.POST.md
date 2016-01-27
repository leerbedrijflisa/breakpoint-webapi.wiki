Projects POST
================

`POST /projects/{organizationSlug}`

Request
-------
Field     			| Description															            							  | ???	     | Allowed values
--------------------|-----------------------------------------------------------------------------------------------------------------|----------|---------------
`Name` 		    	| The project title.                                                            								  | Required | text
`ProjectManager`	| The username of the project manager.                                               							  | Required | text
`CurrentVersion`    | The current version of the project.                                                							  | Required | text
`Members` 		   	| The project members.                                                         									  | Required | text
`Member.Role` 		| The project role of the member as defined in 'groups'                                                           | Required | text
`Member.UserName` 	| The username of the project member                                                           					  | Required | text
`Member.FullName` 	| The full name of the project member                                                         					  | Required | text

###Example
```JSON
{
    "Name": "Web Site",
    "Organization": "contoso",
    "ProjectManager": "bill",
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
```

Availability
------------

**Version**

1.0.0 or higher
