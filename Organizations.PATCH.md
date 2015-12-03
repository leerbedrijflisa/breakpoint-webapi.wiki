Organizations POST
================

`POST /organizations/`

Request
-------
Field           | Description															            | ???	   | Allowed values
----------------|-----------------------------------------------------------------------------------|----------|---------------
`Name` 		    | The name of the organization                                                      | Required | text
`Slug` 		    | The URL slug of the organization                                                  | Required | text
`Members` 		| A list of the organization members                                                | Required | text
`Projects` 		| A list of the projects ran by the organization                                    | Required | text

###Example
```JSON
{
    "Name": "Contoso",
    "Slug": "contoso",
    "Members": [
        "rikpro",
        "jake",
        "john"
    ]
    "Projects": [
        "web-site"
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher