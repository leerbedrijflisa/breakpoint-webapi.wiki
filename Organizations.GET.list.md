Organizations GET list
======================

`GET /organizations/`

Response
--------

Field     		| Description
----------------|----------------------------------------------------------------------------
`name` 		    | The name of the organization.
`slug` 		    | The URL slug of the organization.
`members` 		| A list of the organization members.
`projects` 		| A list of the projects ran by the organization.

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

1.0.0-alpha-5 or higher

