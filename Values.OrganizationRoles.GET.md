Organization Roles GET
================

`GET /values/organization-roles`

Response
-------
```JSON
{
  "manager": "Organization manager",
  "member": "Member"
}
```

Explanation
-----------

This action returns the allowed keywords that the Web API will accept for a organization member role, with a recommended display value for in a UI's.

The Web API will only accept the keywords send by this action.
The Values can be used for translation purposes.

Availability
------------

**Version**

1.0.0-alpha-5 or higher