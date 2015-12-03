User group POST
================

`POST /reports/{organizationSlug}/{projectSlug}/`

Request
-------
Field     			| Description															            | ???	   | Allowed values
--------------------|-----------------------------------------------------------------------------------|----------|---------------
`Level` 		    | The bug report title.                                                             | Required | text
`Name` 		        | The project the bug report is in, as URL slug.                                    | Required | text
`Disabled` 		    | The organization the project is in, as URL slug.                                  | Required | text

###Example
```JSON
{
    "Level": 1,
    "Name": "developer",
    "Disabled": "false",
}
```

Availability
------------

**Version**

1.0.0 or higher
