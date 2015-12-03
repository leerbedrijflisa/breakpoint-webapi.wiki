Reports POST
================

`POST /reports/{organizationSlug}/{projectSlug}/`

Request
-------
Field     			| Description															            | ???	   | Allowed values
--------------------|-----------------------------------------------------------------------------------|----------|---------------
`Title` 		    | The bug report title.                                                             | Required | text
`Project` 		    | The project the bug report is in, as URL slug.                                    | Required | text
`Organization` 		| The organization the project is in, as URL slug.                                  | Required | text
`StepByStep` 		| The instructions to reproduce the bug.				                            | Required | text
`Expectation` 		| The expectation of what happened after reproduction.                              | Required | text
`WhatHappened` 		| What actually happened after reproduction.		                                | Required | text
`Reporter` 		    | The name of the person who reported the bug.				                        | Required | text
`Status` 		    | The status of solving the bug report See section 'Constrained values' for details.| Required | text
`Priority` 		    | The priority to solve the bug. See section 'Constrained values' for details.      | Required | number
`Version` 		    | The application version the bug can be reproduced on.                             | Required | text
`AssignedTo` 		| The group or person the bug report is assigned to.                                | Required | text
`AssignedTo.Type` 	| The type of what / who the bug report is assigned to. Either 'group' or 'person'. | Required | text
`AssignedTo.Value`	| The name of either the group or person the bug report is assigned to.	            | Required | text
`Platform`   		| A list of all platforms the bug can be reproduced on.                             | Optional | text

### Constrained Values
#### Status
Open
Fixed
Won't Fix
Won't Fix (Approved)
Closed

#### Priority
0 = Fix Immediately
1 = Fix before next release
2 = Fix in the next release
3 = Fix whenever

#### AssignedTo
The 'Type' field of AssignedTo is either 'group' or 'person'. A person is a project member, a group is either 'developer', 'tester', or 'manager'

###Example
```JSON
{
    "Title": "Home page missing",
    "Project": "web_site",
    "Organization": "contoso",
    "StepByStep": "Open the home page",
    "Expectation": "The home page opens",
    "WhatHappened": "The 404 page opens",
    "Reporter": "Bill",
    "Status": "Open",
    "Priority": 0
    "Version": "1",
    "AssignedTo": {
        "Type": "group",
        "Value": "developer"
    },
    "Platform": [
        "Internet Explorer 7",
        "Mozilla Firefox",
        "Google Chrome"
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher
