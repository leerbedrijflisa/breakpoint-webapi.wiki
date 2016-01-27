Organizations GET members
======================

`GET organizations/members/{organizationSlug}/`

Response
--------

Field     		| Description
----------------|----------------------------------------------------------------------------
`Name` 		    | The name of the organization.
`Slug` 		    | The URL slug of the organization.
`Members` 		| A list of the organization members
`Projects` 		| A list of the projects ran by the organization.

###Example
```JSON
[
    "bill"
    "jake"
]
```

Availability
------------

**Version**

1.0.0 or higher

