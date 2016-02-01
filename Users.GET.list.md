Users GET list
====================

`GET /users/`

Response
--------

Field      | Description
-----------|---------------------------------------------
`userName` | The bug report title.
`fullName` | The identification number of the bug report.

###Example
```JSON
[
  {
    "userName": "bill",
    "fullName": "Bill Gates"
  },
  {
    "userName": "steve",
    "fullName": "Steve Jobs"
  }
]
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher
