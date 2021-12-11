
There are three ways of defining an object's `path`:
 - Define `path` as a *unix-style* filesystem path (without the starting '/')
 - Define `path` as a `distinguishedName` (preferrably without the domain-part)
 - Define `alias` instead of `path`

----
## `path` using *Unix-style filesystem path*
The `path` of an object may be defined using the format of a unix-style filesystem path.  
```json
{   
    "groupname": "Right.AD.PKI.CertTemplates.Modify",
    "path":      "DRY/Rights/CA/SVC",
    ... 
}
```
In the `DRY.ORG` domain, the above autoconverts to 
```json
{ 
    "groupname": "Right.AD.PKI.CertTemplates.Modify",
    "path": "OU=SVC,OU=CA,OU=Rights,OU=DRY,DC=DRY,DC=ORG",
    ...
}
```
---
## `path` using *distinguishedName*
All parts of a unix-style `path` are interpreted as OUs. To reference an object of which the distinguishedName have one or more *non-OU* elements (not counting the domain parts), define it's `path` using the distingushedName, excluding the domain part. The domain part will be added automatically .  

The following group definition uses an *unix-style* `path` for it's placement in AD, but each `right` is defined with a `path` using a distingushedName (without the domain part).  
```json
{
    "groupname": "Right.AD.PKI.FullAccess",
    "path": "DRY/Rights/AD/SVC",
    "scope": "domain",
    "grouptype": "domainlocal",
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
```



---
## `alias` instead of `path`
You may define an `alias` instead of a path. If so, the object inherits it's path from the OU that is defined with the same `alias`. 

Given the following definition of a security group: 
```json
{
    "groupname": "Role.AD.DomainAdmins",
    "alias": "Roles-SVC",
    "scope": "domain",
    "groupdescription": "Domain Admins in domain '###DomainFQDN###'",
    "grouptype": "global",
    "memberof": [ 
            "Right.AD.Group.DomainAdmins.Member"
    ]
}
```
The group object does not have a `path`, but it has an `alias`, *Roles-SVC*. In the `ou_schema`, the following OU is defined: 
```json
{
    "alias": "Roles-SVC",
    "scope": [ "domain", "site", "computer" ],
    "paths": {
        "domain":"DRY/Roles/DC/SVC",
        "site": "DRY/Roles/DC/SVC/###ADSite###",
        "computer": "DRY/Roles/DC/SVC/###ADSite###/###ComputerName###"
    }	
}

```
The groups `path` will be resolved by searching the `ou_schema` for the object with `alias` *Roles-SVC*, and then search that object's `paths` for a path matching it's scope, *domain*. In this case, it finds the definition `"domain": "DRY/Roles/DC/SVC"`, adds the `path` property to itself, and assignes the value "DRY/Roles/DC/SVC":
```json
{
    "groupname": "Role.AD.DomainAdmins",
    "path": "DRY/Roles/DC/SVC",
    "scope": "domain",
    "grouptype": "global",
    "memberof": [ 
            "Right.AD.Group.DomainAdmins.Member"
    ]
}
```
This way, you may experiment with different OU structures by only modifying the `ou_schema` - all other objects will follow, as long as all referenced aliases are defined.

> **_NOTE:_**  In a *distingushedName* definition, you *may* actually add the domain part as well. The current domain's dN will only be automatically added if a test for *any domain dN* at the far right of the definition fails. To keep your configuration dynamic, you should only add a domain dN if it is referencing an object in a different domain (for instance when there are trusts). In such a case, you should rather replace the foreign domain dN with a replacement string, `###TrustedDomainDN###` and define a variable `{ "name": "TrustedDomainDN", "value": "dc=my,dc=trusted,dc=dom"}` for it. 