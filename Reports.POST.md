Reports POST
================

`POST /reports/{organizationSlug}/{projectSlug}/`

Request
-------
Field     			| Description															            | ???	   | Allowed values
--------------------|-----------------------------------------------------------------------------------|----------|---------------
`title` 		    | The bug report title.                                                             | Required | text
`stepByStep` 		| The instructions to reproduce the bug.				                            | Required | text
`expectation` 		| The expectation of what happened after reproduction.                              | Required | text
`whatHappened` 		| What actually happened after reproduction.		                                | Required | text
`reporter` 		    | The name of the person who reported the bug.				                        | Required | text
`status` 		    | The status of solving the bug report See section 'Constrained values' for details.| Required | text
`priority` 		    | The priority to solve the bug. See section 'Constrained values' for details.      | Required | number
`version` 		    | The application version the bug can be reproduced on.                             | Required | text
`assignedTo` 		| The group or person the bug report is assigned to.                                | Required | text
`assignedTo.type` 	| The type of what / who the bug report is assigned to. Either 'group' or 'person'. | Required | text
`assignedTo.value`	| The name of either the group or person the bug report is assigned to.	            | Required | text
`platforms`   		| A list of all platforms the bug can be reproduced on.                             | Optional | text

### Constrained Values
#### Status
Open
Fixed
Won't Fix
Won't Fix (Approved)
Closed

#### Priority
FixImmediately
FixBeforeRelease
FixNextRelease
FixWhenever

#### AssignedTo
The 'Type' field of AssignedTo is either 'group' or 'person'. A person is a project member, a group is either 'developer', 'tester', or 'manager'

###Example
```JSON
{
    "title": "Home page missing",
    "stepByStep": "Open the home page",
    "expectation": "The home page opens",
    "whatHappened": "The 404 page opens",
    "reporter": "Bill",
    "status": "Open",
    "priority": 0
    "version": "1",
    "assignedTo": {
        "type": "group",
        "value": "developer"
    },
    "platforms": [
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
