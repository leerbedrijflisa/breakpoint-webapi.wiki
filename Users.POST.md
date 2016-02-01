Users POST
================

`POST /users/`

Request
-------
Field     			| Description															            | ???	   | Allowed values
--------------------|-----------------------------------------------------------------------------------|----------|---------------
`userName` 		    | The username to log in with                                                       | Required | text
`fullName` 		    | The user's full name                                                              | Required | text

###Example
```JSON
{
    "userName": "bill",
    "fullName": "Bill Gates",
}
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher