Organizations GET single
======================

`GET organizations/{organizationSlug}/`

Response
--------

Field     		| Description
----------------|----------------------------------------------------------------------------
`name` 		    | The name of the organization.
`slug` 		    | The URL slug of the organization.
`members` 		| A list of the organization members.
`platforms`     | A list of the platforms that are being developed on in the organization.

###Example
```JSON
{
    "name": "Contoso",
    "slug": "contoso",
    "members": [
        "bill"
        "jake"
    ],
    "platforms": [
        "Windows 10"
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher

