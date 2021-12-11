The `ou_schema` defines your directory structure. Each OU define one alias, but *may have* up to three paths - one for each `scope`. All OU definition's paths are created.  

```json
"ou_schema": [
    {
        "alias": "Roles-SVC",
        "scope": [ "domain", "site", "computer" ],
        "description": "OU for Service Roles of role 'XCH'",
        "paths": 
        {
            "domain": "XCH/SVC",
            "site": "XCH/SVC/###ADSite###",
            "computer": "XCH/SVC/###ADSite###/###ComputerName###"
        }
    }
]
```
> **_NOTE:_**  The fact that in this example, the `site` scope path is below the `domain` scope path, and the `computer` scope path is below the `site` scope path, is just *a choice* - it doesn't have to be. The paths may be separated, not building on eachother.

---
## Chained OU defintions
The OU schema may, or may not, have OU defintions that build on the path of other OU defintions (*chained OU definitions*). Consider the OU definition below. It defines the `alias` *Roles-Root*, which is the root OU for role groups. It provides only one path, which is for the *domain*-scope.  
```json
"ou_schema": [
    {
        "alias": "Roles-Root",
        "scope": [ "domain" ],
        "description": "Root OU for Role groups",
        "paths": {
            "domain":"DRY/Roles"
        }   
    }
]
```

Now consider the following OU defintion. It defines the `alias` *Roles-OS*, and defines paths of all 3 scopes by using the `parents` property. Each parent definition references the `"alias": "Roles-Root"`, in the scope *domain* (`"parentscope": "domain"`), which is the OU definition in the example above.   
```json
"ou_schema": [
    {
        "alias": "Roles-OS",
        "scope": [ "domain", "site", "computer" ],
        "description": "OU for OS Roles of role 'XCH'",
        "parents": 
        [
            {
                "alias": "Roles-Root",
                "scope": "domain",
                "parentscope": "domain",
                "child": "XCH/OS"
            },
            {
                "alias": "Roles-Root",
                "scope": "site",
                "parentscope": "domain",
                "child": "XCH/OS/###ADSite###"
            },
            {
                "alias": "Roles-Root",
                "scope": "computer",
                "parentscope": "domain",
                "child": "XCH/OS/###ADSite###/###ComputerName###"
            }
        ]	
    }
]
```
Upon execution, the definition will resolve it's definite paths by combining parent path with child path, and ultimately resolve the below: 
```json
"ou_schema": [
    {
        "alias": "Roles-OS",
        "scope": [ "domain", "site", "computer" ],
        "description": "OU for OS Roles of role 'XCH'",
        "paths": {
            "domain":"DRY/Roles/XCH/OS",
            "site": "DRY/Roles/XCH/OS/###ADSite###",
            "computer": "DRY/Roles/XCH/OS/###ADSite###/###ComputerName###"
        }	
    }
]
```
Objects that reference the `alias` *Roles-OS* will now be able to resolve the `path` for their `scope`s.

---
## Example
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