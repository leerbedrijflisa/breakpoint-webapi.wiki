Projects PATCH members
================

`PATCH /projects/{organizationSlug}/{projectSlug}/members/`

Request
-------
Field     			| Description															            							  | ???	     | Allowed values
--------------------|-----------------------------------------------------------------------------------------------------------------|----------|---------------
`Name` 		    	| The project title.                                                            								  | Required | text
`Organization` 		| The organization the project belongs to.                                          							  | Required | text
`ProjectManager`	| The username of the project manager.                                               							  | Required | text
`Version` 		    | The current version of the project.                                                     					      | Required | text

###Example
```JSON
{
    "Sender": "Bill",
    "Type": "add",
    "Member": "John",
    "Role": "tester"
}
```

```JSON
{
    "Sender": "Bill",
    "Type": "remove",
    "Member": "Jake"
}
```

```JSON
{
    "Sender": "Bill",
    "Type": "update",
    "Member": "Jake",
    "Role": "manager"
}
```

Availability
------------

**Version**

1.0.0 or higher
