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

###Example
```JSON
{
    "name": "Contoso",
    "slug": "contoso",
    "members": [
        "bill"
        "jake"
    ]
}
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher

