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
`reporter` 		    | The name of the person who reported the bug.				                        | Required | text (project member)
`status` 		    | The status of solving the bug report.                                             | Required | text (open, fixed, wontFix, wontFixApproved, closed)
`priority` 		    | The priority to solve the bug.                                                    | Required | text (immediately, beforerelease, nextrelease, whenever)
`version` 		    | The application version the bug can be reproduced on.                             | Required | text
`assignedTo` 		| The group or person the bug report is assigned to.                                | Required | object
`assignedTo.type` 	| The type of what / who the bug report is assigned to.                             | Required | text (group, person)
`assignedTo.value`	| The name of either the group or person the bug report is assigned to.	            | Required | text (When assignedTo.type is group: developer, manager, tester. When assignedTo.type is person: an existing project members username)
`platforms`   		| A list of all platforms the bug can be reproduced on.                             | Optional | text

###Example
```JSON
{
    "title": "Home page missing",
    "stepByStep": "Open the home page",
    "expectation": "The home page opens",
    "whatHappened": "The 404 page opens",
    "reporter": "Bill",
    "status": "open",
    "priority": "immediately"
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

Response
--------

Field     									| Description
--------------------------------------------|----------------------------------------------------------------------------
`title`										| The bug report title.
`number`								    | The identification number of the bug report.
`project`									| The project the bug report is in, as URL slug. 
`organization`								| The organization the project is in, as URL slug. 
`stepByStep`								| The instructions to reproduce the bug.
`expectation`								| The expectation of what happened after reproduction.
`whatHappened`								| What actually happened after reproduction.
`reporter`									| The name of the person who reported the bug.
`reported`									| The date at which the bug was reported.
`status`									| The status of solving the bug report.
`priority`									| The priority to solve the bug report.
`version`									| The application version the bug can be reproduced on.    
`assignedTo` 		                        | The group or person the bug report is assigned to.
`assignedTo.type`                           | The type of what / who the bug report is assigned to. Either 'group' or 'person'.
`assignedTo.value`	                        | The name of either the group or person the bug report is assigned to.
`platforms`									| A list of all platforms the bug can be reproduced on.

###Example
```JSON
{
    "title": "Home page missing",
    "number": "351",
    "project": "web_site",
    "organization": "contoso",
    "stepByStep": "Open the home page",
    "expectation": "The home page opens",
    "whatHappened": "The 404 page opens",
    "reporter": "Bill",
    "reported": "2015-12-02T14:05:05.6629160",
    "status": "open",
    "priority": "immediately",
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

1.0.0-alpha-5 or higher
