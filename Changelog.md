# Changelog Breakpoint Web API
## Version 1.0.0-Alpha-2
### Features
-	A method of filtering on reported date has been added.
-	All platforms that have been used by the organization can be requested. More information can be found in the platforms.GET document of the documentation.

### Fixes / Changes
-	Authentication has been rebuilt to use JWT tokens instead of the username. More information can be found in the Authentication document of the documentation. This has invalidated some URI's.
These changes can be found in the respective controllers.
-	Patching has been rebuilt to use proper patch requests. More information and examples can be found in the Patch documents related to the respective controllers.
-   Several URI's have changed. See the documentation for details.