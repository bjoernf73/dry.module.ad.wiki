`role_groups` are security groups of any kind. They may be `memberof` other groups, and may have `member`s. They cannot have rights. They should be nested into `rights_groups` in order to supply the role with the rights needed to perform a function. 

Following this concept, you may always look at a `role_groups` memberships in `rights_groups` to determine what rights the role is delegated. 

If you don't want to separate roles and rights in this way, ignore `role_groups`, and use only `rights_groups`.

---
## Example
```json
"role_groups": 
[
    {
        "groupname": "Role.AD.DomainAdmins",
        "alias": "Roles-Protected",
        "scope": "domain",
        "groupdescription": "Domain Admins in domain '###DomainFQDN###'",
        "grouptype": "global",
        "memberof": [ 
                "Right.AD.Group.DomainAdmins.Member"
        ]
    },
    {
        "groupname": "Role.AD.EnterpriseAdmins",
        "alias": "Roles-Protected",
        "scope": "domain",
        "groupdescription": "Enterprise Admins in domain '###DomainFQDN###'",
        "grouptype": "global",
        "memberof": [
            "Right.AD.Group.EnterpriseAdmins.Member"
        ]
    },   
    {
        "groupname": "Role.AD.SchemaAdmins",
        "alias": "Roles-Protected",
        "scope": "domain",
        "groupdescription": "Schema Admins in domain '###DomainFQDN###'",
        "grouptype": "global",
        "memberof": [
            "Right.AD.Group.SchemaAdmins.Member"
        ],
        "member": [
            "SVC-CA-DeployAdmin"
        ]
    }
]
```
