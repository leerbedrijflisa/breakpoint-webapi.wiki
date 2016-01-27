Organizations GET list
======================

`GET /organizations/`

Response
--------

Field     		| Description
----------------|----------------------------------------------------------------------------
`Name` 		    | The name of the organization.
`Slug` 		    | The URL slug of the organization.
`Members` 		| A list of the organization members.
`Projects` 		| A list of the projects ran by the organization.

###Example
```JSON
[
	{
		"name": "Contoso",
		"slug": "contoso",
		"members": [
			"bill"
			"jake"
		],
		"projects": [
			"web-site"
		]
	}
]
```

Availability
------------

**Version**

1.0.0 or higher

