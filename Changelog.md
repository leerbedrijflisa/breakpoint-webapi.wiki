# Changelog Breakpoint Web API

## Version 1.0.0-Alpha-3
### Features
-	Reports can be filtered by the year they were reported in. See the Reports.GET.list document for more information.
-   The priority, status, assignee and version filters support multiple values. See the Reports.GET.list document for more information.
-   Constrained values for Statuses and Project roles can now be requested, with a suggested display value for UI's included.
-   Future constrained values for Organization roles can now be requested. Roles in organizations are not yet implemented.
-   There is a field 'CurrentVersion' in a project, for the most current version of a project. This field can be filled in when POSTing a project, and PATCHed later.

### Fixes / Changes
-	When sending a POST or PATCH request, the sent fields are verified, and only fields part of the requests specified in the documentation are allowed.
-	Priorities are no longer an integer, but string. Allowed values can be found in the Reports.POST and Reports.GET.list documents, and requested with /values/priorities.
-	Filters are now all applied through the query string.

## Version 1.0.0-Alpha-2
### Features
-	A method of filtering on reported date has been added.
-	All platforms that have been used by the organization can be requested. More information can be found in the platforms.GET document of the documentation.

### Fixes / Changes
-	Authentication has been rebuilt to use JWT tokens instead of the username. More information can be found in the Authentication document of the documentation. This has invalidated some URI's. 
These changes can be found in the respective controllers.
-	Patching has been rebuilt to use proper patch requests. More information and examples can be found in the Patch documents related to the respective controllers.
-   Several URI's have changed. See the documentation for details.