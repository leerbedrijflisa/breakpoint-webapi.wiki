Organizations GET single
======================

`GET organizations/{organizationSlug}/`

Response
--------

Field     		| Description
----------------|----------------------------------------------------------------------------
`Name` 		    | The name of the organization.
`Slug` 		    | The URL slug of the organization.
`Members` 		| A list of the organization members.
`Platforms`     | A list of the platforms that are being developed on in the organization.

###Example
```JSON
{
    "Name": "Contoso",
    "Slug": "contoso",
    "Members": [
        "bill"
        "jake"
    ],
    "Platforms": [
        "Windows 10"
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher

