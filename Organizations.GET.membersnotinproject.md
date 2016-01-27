Organizations GET single
======================

`GET organizations/members/new/{organizationSlug}/{projectSlug}`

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
    "john"
]
```

Availability
------------

**Version**

1.0.0 or higher

