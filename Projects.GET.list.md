Projects GET list
====================

`GET /projects/{organizationSlug}/{username}/`

Response
--------

Field     			| Description
--------------------|----------------------------------------------------------------------------
`Slug`              | The project URL slug.
`Name` 		    	| The project title.                                                            								  
`Organization` 		| The organization the project belongs to.                                          							  
`ProjectManager`	| The username of the project manager.                                               							  
`Version` 		    | The current version of the project.                                                							  
`Groups` 		    | The groups project members can belong to.                                     								  
`Group.Level` 		| The permission level of the group members. The higher the number, the higher the group stands in the hierarchy. 
`Group.Name` 		| The name of the group.                                                   										  
`Group.Disabled` 	| ---                                                         													  
`Members` 		   	| The project members.                                                         									  
`Member.Role` 		| The project role of the member as defined in 'groups'                                                           
`Member.UserName` 	| The username of the project member                                                           					  
`Member.FullName` 	| The full name of the project member                                                         					  

###Example
```JSON
[
	{
		"Slug": "web_site"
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
]
```

Availability
------------

**Version**

1.0.0 or higher
