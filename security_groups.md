`security_groups` are security groups of any kind. They may be `memberof` other groups, and may have `member`s. They may also be given a set of `rights`.

## `rights`
Use any of the 6 constructors of the .net class `System.DirectoryServices.ActiveDirectoryAccessRule`, by specifying a valid combination of the properties `ActiveDirectoryRights`, `AccessControlType`, `ObjectType`, `InheritedObjectType` and `ActiveDirectorySecurityInheritance`, along with the `path` (or `alias`) of the Active Directory object on which to add the ACL. 

---
## Example
```json
"security_groups": [
    {
        "name": "Right.AD.PKI.FullAccess",
        "alias": "Groups",
        "groupscope": "domainlocal",
        "description": "Full access to PKI",
        "rights": [ 
            {
                "path": "CN=Public Key Services,CN=Services,CN=Configuration",
                "activedirectoryrights": "GenericAll",
                "accesscontroltype": "Allow",
                "activedirectorysecurityinheritance": "All"
            },
            {
                "path": "CN=Cert Publishers,CN=Users",
                "activedirectoryrights": "WriteProperty",
                "objecttype":  "Member",
                "accesscontroltype": "Allow",
                "activedirectorysecurityinheritance": "None"
            }
        ],
        "member": [ 
            "Role.PKI.Administrators",
            "Role.AD.FullAdmins"
        ],
        "memberof": [ 
            "Right.PKI.SomeGroup",
            "Right.PKI.SomeOtherGroup"
        ]
    }
]
```