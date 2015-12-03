Users POST
================

`POST /users/`

Request
-------
Field     			| Description															            | ???	   | Allowed values
--------------------|-----------------------------------------------------------------------------------|----------|---------------
`Username` 		    | The username to log in with                                                       | Required | text
`FullName` 		    | The user's full name                                                              | Required | text

###Example
```JSON
{
    "Username": "bill",
    "FullName": "Bill Gates",
}
```

Availability
------------

**Version**

1.0.0 or higher
