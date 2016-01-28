Reports GET list
====================

`GET /reports/{organizationSlug}/{projectSlug}/`

Filter
------
Reports can be filtered using the query string. The following filters are supported. 

If additional values are specified, the filter values are limited to those. Filtering on dates is limited to values past 01-01-1970.

Certain filters also support multiple values. To filter on OR basis, use a ',' as value delimiter. To filter on AND basis, use a '+' as delimiter.

Field     			     | Values                                                                           | Multiple 
-------------------------|----------------------------------------------------------------------------------|---------
title                    |                                                                                  | 
reporter                 | 																					| OR
reported				 | Today, Yesterday, X days ago, Last x days, monthname and monthnames with a year. |
priority 				 | immediately, beforerelease, nextrelease and whenever                             | OR
version                  | 																					| OR
status                   | open, fixed, wontFix, wontFixApproved, closed                                    | OR
assignedTo               | Can be used to filter on either member or group name. Group names are: manager, developer, tester. Filtering on either 'member' or 'group' allows filtering on assignee type. | OR

Response
--------
Field     									| Description
--------------------------------------------|----------------------------------------------------------------------------
`Title`										| The bug report title.
`Number`								    | The identification number of the bug report.
`Project`									| The project the bug report is in, as URL slug. 
`Organization`								| The organization the project is in, as URL slug. 
`StepByStep`								| The instructions to reproduce the bug.
`Expectation`								| The expectation of what happened after reproduction.
`WhatHappened`								| What actually happened after reproduction.
`Reporter`									| The name of the person who reported the bug.
`Reported`									| The date at which the bug was reported.
`Status`									| The status of solving the bug report.
`Priority`									| The priority to solve the bug report.
`Version`									| The application version the bug can be reproduced on.    
`AssignedTo` 		                        | The group or person the bug report is assigned to.
`AssignedTo.Type`                           | The type of what / who the bug report is assigned to. Either 'group' or 'person'.
`AssignedTo.Value`	                        | The name of either the group or person the bug report is assigned to.
`Platforms`									| A list of all platforms the bug can be reproduced on.

###Example
```JSON
[
	{
		"Title": "Home page missing",
		"Number": "351",
		"Project": "web_site",
		"Organization": "contoso",
		"StepByStep": "Open the home page",
		"Expectation": "The home page opens",
		"WhatHappened": "The 404 page opens",
		"Reporter": "Bill",
		"Reported": "2015-12-02T14:05:05.6629160",
		"Status": "Open",
		"Priority": "FixImmediately",
		"Version": "1",
		"AssignedTo": {
			"Type": "group",
			"Value": "developer"
		},
		"Platforms": [
			"Internet Explorer 7",
			"Mozilla Firefox",
			"Google Chrome"
		]
	},
	{
		"Title": "Search page shows only incorrect results",
		"Number": "352",
		"Project": "web_site",
		"Organization": "contoso",
		"StepByStep": "Search a term",
		"Expectation": "You get all matching values listed",
		"WhatHappened": "All non-matching values are listed",
		"Reporter": "Bill",
		"Reported": "2015-12-02T14:25:07.6625250",
		"Status": "Open",
		"Priority": "FixBeforeRelease",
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
]
```


Availability
------------

**Version**

1.0.0 or higher
