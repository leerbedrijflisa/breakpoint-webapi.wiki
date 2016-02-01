Statuses GET
================

`GET /values/statuses`

Response
-------
```JSON
{
  "open": "Open",
  "fixed": "Fixed",
  "wontFix": "Won't Fix",
  "wontFixApproved": "Won't Fix (Approved)",
  "closed": "Closed"
}
```

Explanation
-----------

This action returns the allowed keywords that the Web API will accept for a report status, with a recommended display value for in UI's.

The Web API will only accept the keywords send by this action.
The Values can be used for translation purposes.

Availability
------------

**Version**

1.0.0-alpha-5 or higher