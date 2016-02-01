Organizations POST
================

`POST /organizations/`

Request
-------
Field           | Description															            | ???	   | Allowed values
----------------|-----------------------------------------------------------------------------------|----------|---------------
`name` 		    | The name of the organization                                                      | Required | text
`members` 		| A list of the organization members                                                | Required | text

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

1.0.0-alpha-5 or higher