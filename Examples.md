The below are examples of all *json-configured* configuration types. Most properties are hopefully somewhat self-explanatory, but you'de be well advised to read through the *Concepts* pages to understand the concepts of *Scopes*, and how *aliases* relates to the `ou_schema`.  

## `ou_schema`
```json	
"ou_schema": 
[
    {
        "alias": "Computer-Servers-Root",
        "scope": [ "domain" ],
        "tags": [ "servers" ],
        "description": "Root OU for Server Computer Objects",
        "paths": {
            "domain": "###org###/Servers" 
        }
    },
    {
        "alias": "Computer-Servers-Win-Core",
        "scope": [ "domain" ],
        "tags": [ "windows", "core", "servers" ],
        "description": "OU for Windows Server Core Computer Objects",
        "parents": [
            {
                "alias": "Computer-Servers-Root",
                "parentscope" : "domain",
                "scope": "domain",
                "child": "Win/Core" 
            },
            {
                "alias": "Computer-Servers-Root",
                "parentscope" : "domain",
                "scope": "site",
                "child": "Win/Core/###adsite###" 
            }
        ]
    }
]
```

## `rights_groups` and their `rights`, `member` and `memberof`
```json
"rights_groups": [
    {
        "groupname": "Right.AD.PKI.FullAccess",
        "alias": "Rights-SVC",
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
## `role_groups` and their `member` and `memberof`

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

## `gpo_imports`

```json
"gpo_imports": 
[
    {
        "name": "DoD Windows 10 STIG Computer v2r2",
        "type": "backup",
        "scope": "domain"
    },
    {
        "name": "DoD Windows 10 STIG User v2r2",
        "type": "json",
        "scope": "domain"
    },
    {
        "name": "Site - Site Settings - v1r0",
        "targetname": "###ADSite### - Site Settings - v1r0",
        "type": "backup",
        "scope": "site"
    }
    {
        "name": "Schannel Hardening - v0r4",
        "type": "backup",
        "scope": "domain"
    }
]
```

## `gpo_links`
```json
"gpo_links": 
[
    {
        "alias":  "DomainControllers",
        "scope": "domain",
        "description": "GPOs linked at Domain Controllers OU",
        "gplinks": 
        [
            {
                "name": "###DomainNB### - Schannel Hardening - v0r4",
                "order": 1,
                "enforced": true
            },
            {
                "name": "###DomainNB### - Server Baseline Exceptions - v0r6",
                "order": 2,
                "enforced": false
            },
            {
                "name": "DoD Windows Server 2019 Domain Controller STIG Computer v2r2",
                "order": 3
            },
            {
                "name": "DoD Windows Server 2019 Domain Controller STIG User v2r2",
                "order": 4
            }
        ]
    }
]
```

## `users` and their `memberof` and `password`
```json
"users":
[
    {
        "name": "Deploy-CA-Admin",
        "alias": "Users-DeployUsers",
        "scope": [ "domain"],
        "description": "AD Certificate Services Deployment User",
        "cannotchangepassword": true,
        "passwordneverexpires": false,
        "changepasswordatlogon": false,
        "memberof": [ 
            "Role.CA.Deploy",
            "Role.AD.CADeploy"
        ],
        "password": {
            "get_or_generate": "get"
        }
    },
    {
        "name": "AnotherUser",
        "alias": "Users-EndUsers",
        "scope": [ "domain"],
        "description": "Some random end user",
        "cannotchangepassword": false,
        "passwordneverexpires": false,
        "changepasswordatlogon": true,
        "memberof": [ 
            "Role.WS10.EndUsers"
        ],
        "password": {
            "get_or_generate": "generate"
        }
    }
]
```

## `wmi_filters` and their `links`
```json
"wmi_filters": 
[
    {
        "name": "Windows 10",
        "description": "Windows 10",
        "scope": "domain",
        "queries": [
            "Select * from Win32_OperatingSystem WHERE Version LIKE \"10.0.%\" and ProductType = \"1\""
        ],
        "links": ["DoD Windows 10 STIG Computer v2r2"]
    },
    {
        "name": "Windows Server 2019",
        "description": "Windows Server 2019",
        "scope": "domain",
        "queries": [
            "Select * from Win32_OperatingSystem WHERE Version LIKE \"10.0%\" AND (ProductType = \"2\" or ProductType = \"3\")",
            "Select * from Win32_OperatingSystem WHERE Caption LIKE \"%2019%\""
        ],
        "links": [
            "DoD Windows Server 2019 Member Server STIG Computer v2r2",
            "DoD Windows Server 2019 Domain Controller STIG Computer v2r2"
        ]
    }
]
```

## `ad_schema`
### *ASchemaUpdateFile.ldf* 
```ldf

```

### *ASchemaUpdateFile.json* 
```json

```