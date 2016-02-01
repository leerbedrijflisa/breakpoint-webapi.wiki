Reports GET list
====================

`GET /reports/{organizationSlug}/{projectSlug}/`
`GET /reports/{organizationSlug}/{projectSlug}/?priority=immediately`
`GET /reports/{organizationSlug}/{projectSlug}/?priority=immediately,beforerelease`
`GET /reports/{organizationSlug}/{projectSlug}/?priority=immediately&version=1`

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
[
	{
		"title": "Home page missing",
		"number": "351",
		"project": "web_site",
		"organization": "contoso",
		"stepByStep": "Open the home page",
		"expectation": "The home page opens",
		"whatHappened": "The 404 page opens",
		"reporter": "Bill",
		"reported": "2015-12-02T14:05:05.6629160"
		"status": "Open",
		"priority": "FixImmediately"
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
	},
	{
		"title": "Search page shows only incorrect results",
		"number": "352",
		"project": "web_site",
		"organization": "contoso",
		"stepByStep": "Search a term",
		"expectation": "You get all matching values listed",
		"whatHappened": "All non-matching values are listed",
		"reporter": "Bill",
		"reported": "2015-12-02T14:25:07.6625250"
		"status": "Open",
		"priority": "FixBeforeRelease"
		"version": "1",
		"assignedTo": {
			"type": "group",
			"value": "developer"
		},
		"platform": [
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

1.0.0-alpha-5 or higher
