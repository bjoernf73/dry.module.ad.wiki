The below are examples of all *json-configured* configuration types. Most properties are hopefully somewhat self-explanatory, but you'de be well advised to read through the *Concepts* pages to understand the concepts of *Scopes*, and how *aliases* relates to the `ou_schema`.  

## `ou_schema`
```json	
"ou_schema": 
[
    {
        "alias": "DomainControllers",
        "description": "Domain Controllers OU",
        "path": "Domain Controllers"
    },
    {
        "alias": "CompanyRoot",
        "description": "Root OU for my resources",
        "path": "MyCompany"
    },
    {
        "alias": "ServersRoot",
        "description": "Root OU for computer objects of servers",
        "parent_alias": "CompanyRoot",
        "child_path": "Servers"	
    },
    {
        "alias": "ServersWin",
        "description": "OU for computer objects of Windows servers",
        "parent_alias": "ServersRoot",
        "child_path": "Windows"	
    },
    {
        "alias": "Groups",
        "description": "OU for security groups",
        "parent_alias": "CompanyRoot",
        "child_path": "Groups"	
    },
    ...
]
```

## `security_groups` and their `rights`, `member` and `memberof`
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


## `gpo_imports`

```json
"gpo_imports": 
[
    {
        "name": "DoD Windows Server 2019 Domain Controller STIG Computer v2r2",
        "type": "backup",
    },
    {
        "name": "DoD Windows Server 2019 Domain Controller STIG User v2r2",
        "type": "json"
    },
    {
        "name": "Site - Site Settings - v1r0",
        "targetname": "###ADSite### - Site Settings - v1r0",
        "type": "backup",
        "scope": "site"
    }
    {
        "name": "Schannel Hardening - v0r4",
        "type": "backup"
    }
]
```

## `gpo_links`
```json
"gpo_links": 
[
    {
        "alias":  "DomainControllers",
        "description": "GPOs linked at Domain Controllers OU",
        "gplinks": 
        [
            {
                "name": "###ADSite### - Site Settings - v1r0",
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
        "queries": [
            "Select * from Win32_OperatingSystem WHERE Version LIKE \"10.0.%\" and ProductType = \"1\""
        ],
        "links": ["DoD Windows 10 STIG Computer v2r2"]
    },
    {
        "name": "Windows Server 2019",
        "description": "Windows Server 2019",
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
