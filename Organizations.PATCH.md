Organizations PATCH
================

`PATCH /organizations/(organization_name)`

Request
-------

Action		| Field   										| Allowed values
------------|-----------------------------------------------|---------------
`Add`		| members						 				| text
`Remove`	| members						 				| text


###Example
```JSON
{
	"action": "replace",
	"field": "members",
	"value": "Bill"
}
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher