
There are three ways of defining an object's `path`:
 - Define `path` as a *unix-style* filesystem path (without the starting '/')
 - Define `path` as a `distinguishedName` (preferrably without the domain-part)
 - Define `alias` instead of `path`

----
## `path` using *Unix-style filesystem path*
The `path` of an object may be defined using the format of a unix-style filesystem path.  
```json
{   
    "name": "Right.AD.PKI.CertTemplates.Modify",
    "path": "DRY/Rights/CA/SVC",
    ... 
}
```
In the `DRY.ORG` domain, the above autoconverts to 
```json
{ 
    "name": "Right.AD.PKI.CertTemplates.Modify",
    "path": "OU=SVC,OU=CA,OU=Rights,OU=DRY,DC=DRY,DC=ORG",
    ...
}
```
---
## `path` using *distinguishedName*
All parts of a unix-style `path` are interpreted as OUs. To reference an object of which the distinguishedName have one or more *non-OU* elements (not counting the domain parts), define it's `path` using the distingushedName, excluding the domain part. The domain part will be added automatically.  

The following group definition uses an *unix-style* `path` for it's placement in AD, but each `right` is defined with a `path` using a distingushedName (without the domain part).  
```json
"security_groups": [
    {
        "name": "Right.AD.PKI.FullAccess",
        "path": "DRY/Rights/AD/SVC",
        "groupscope": "domainlocal",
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
        ]
    }
]
```

---
## `alias` instead of `path`
You may define an `alias` instead of a path. If so, the object inherits it's path from the OU that is defined with the same `alias`. 

Given the following definition of a security group: 
```json
"security_groups": [
    {
        "name": "Role.AD.DomainAdmins",
        "alias": "Groups",
        "description": "Domain Admins in domain '###DomainFQDN###'",
        "groupscope": "global",
        "memberof": [ 
                "Right.AD.Group.DomainAdmins.Member"
        ]
    }
]
```
The group object does not have a `path`, but it has an `alias`, *Groups*. In the `ou_schema`, the following OUs are defined:
```json
"ou_schema": [
    {
        "alias": "CompanyRoot",
        "description": "Root OU for my resources",
        "path": "MyCompany"
    },
    {
        "alias": "Groups",
        "description": "OU for my Security Groups",
        "parent_alias": "CompanyRoot",
        "child_path": "Groups"	
    },
]

```
The groups `path` will be resolved by searching the `ou_schema` for the object with `alias` *Groups*. That group may rely on a parent, or a chain of parents, or it can be an independently defined path to an OU.

> **_NOTE:_**  In a *distingushedName* definition, you *may* actually add the domain part as well. The current domain's dN will only be automatically added if a test for *any domain dN* at the far right of the definition fails. To keep your configuration dynamic, you should only add a domain dN if it is referencing an object in a different domain (for instance when there are trusts). In such a case, you should rather replace the foreign domain dN with a replacement string, `###TrustedDomainDN###` and define a variable `{ "name": "TrustedDomainDN", "value": "dc=my,dc=trusted,dc=dom"}` for it. 