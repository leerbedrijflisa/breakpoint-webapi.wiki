Organizations GET single
======================

`GET organizations/get/{organizationSlug}/`

Response
--------

Field     		| Description
----------------|----------------------------------------------------------------------------
`Name` 		    | The name of the organization
`Slug` 		    | The URL slug of the organization
`Members` 		| A list of the organization members
`Projects` 		| A list of the projects ran by the organization

###Example
```JSON
{
    "Name": "Contoso",
    "Slug": "contoso",
    "Members": [
        "bill"
        "jake"
    ],
    "Projects": [
        "web-site"
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher

