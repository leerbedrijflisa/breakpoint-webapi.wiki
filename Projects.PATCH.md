Projects PATCH

================



`PATCH /projects/{organizationSlug}/{projectSlug}/`



Request

-------

Patchable field     			| Description | Allowed actions
--------------------|-------------|------------------------------------------------------
`currentVersion` 		    | The current version of the project.	| `replace`
`members`					| The members of the project.			| `add` `remove`

`action` 		   	| Patch action, either replace, add or remove                                      								  | Required | text

`field` 			| The property to patch							                                     							  | Required | text

`value`				| The value to set or add to the property                                             							  | Required | text



###Example

```JSON
[
    {

        "action": "replace",

        "field": "currentVersion",

        "value": "1.0.0-alpha-5"

    },
    {
        "Action": "add",
        "Field": "members",
        "Value": {
            "Role": "manager",
            "Username": "henk",
            "FullName": "Henk Henkerson"
        }
    }
]
```



Availability

------------



**Version**

1.0.0-alpha-5 or higher

