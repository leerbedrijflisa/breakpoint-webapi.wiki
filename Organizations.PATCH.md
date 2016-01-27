Organizations POST
================

`POST /organizations/`

Request
-------
Field     			| Description															            							  | ???	     | Allowed values
--------------------|-----------------------------------------------------------------------------------------------------------------|----------|---------------
`Action` 		   	| Patch action, either replace, add or remove                                      								  | Required | text
`Field` 			| The property to patch							                                     							  | Required | text
`Value`				| The value to set or add to the property                                             							  | Required | text

###Example
```JSON
{
	"action": "Replace",
	"field": "Title",
	"value": "Microsoft"
}
```

Availability
------------

**Version**

1.0.0 or higher