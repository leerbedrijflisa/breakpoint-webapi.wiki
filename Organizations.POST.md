Organizations POST
================

`POST /organizations/`

Request
-------
Field           | Description															            | ???	   | Allowed values
----------------|-----------------------------------------------------------------------------------|----------|---------------
`Name` 		    | The name of the organization                                                      | Required | text
`Members` 		| A list of the organization members                                                | Required | text

###Example
```JSON
{
    "name": "Contoso",
    "members": [
        "rikpro",
        "jake"
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher