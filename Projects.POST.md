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
`Groups` 		    | The groups project members can belong to.                                     								  | Required | text
`Group.Level` 		| The permission level of the group members. The higher the number, the higher the group stands in the hierarchy. | Required | text
`Group.Name` 		| The name of the group.                                                   										  | Required | text
`Group.Disabled` 	| ---                                                         													  | Required | text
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
    "Version": "1",
    "Groups": [
        {
            "Level": 0,
            "Name": "tester",
            "Disabled": false
        },
        {
            "Level": 1,
            "Name": "developer",
            "Disabled": false
        },
        {
            "Level": 2,
            "Name": "manager",
            "Disabled": false
        }
    ],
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
