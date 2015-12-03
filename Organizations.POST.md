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

###Example
```JSON
{
    "Name": "Contoso",
    "Slug": "contoso",
    "Members": [
        "rikpro",
        "jake"
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher