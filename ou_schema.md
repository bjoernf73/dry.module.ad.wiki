The `ou_schema` defines your directory structure. Each OU define one `alias`, that may be used on other objects instead of `path`. 

OU's can specify a `path` directly, or by the properties `parent_alias` and `child_path`. If the latter, the objects inherits it's parent path, and adds the child path. This way, you may change large OU structures by only changing a few definitions in your OU schema. All objects that uses `alias` instead of `path` will follow. 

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
