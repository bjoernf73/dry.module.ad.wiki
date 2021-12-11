## Replacement patterns
A replacement pattern works like a variable - it replaces something. In your configuration, you may use a `name` with triple hashes (`###`) on each side, on any element in
- json configurations
- gpo migration tables
- ldf schema extensions

The following json contains the replacement patterns `###org###` and `###role###`
```json
{
    "paths": {
        "domain":"###org###/roles/###role###"
    }
}
```
For these patterns to be replaced, you must supply two objects with a name and value property, for instance
```json
[
    {
        "name": "org",
        "value": "snake"
    },
    {
        "name": "role",
        "value": "ca"
    }
]
```
Ultimately, the configuration will resolve to 
```json
{
    "paths": {
        "domain":"snake/roles/ca"
    }
}
```

---
## Default replacement objects
A few replacement objects are automatically created, so you may use their replacement patterns, without supplying replacement objects for them. These objects are `DomainNB`, `DomainFQDN` and `DomainDN`, and optionally `adsite` and `computername`. If an execution is performed in the *SNAKEOIL.COM* domain, the following replacement objects are autocreated (given that the domain's NetBIOS name is 'SNAKEOIL'): 
```json
[
    {
        "name": "domainnb",
        "value": "snakeoil"
    },
    {
        "name": "domainfqdn",
        "value": "snakeoil.com"
    },
    {
        "name": "domaindn",
        "value": "dc=snakeoil,dc=com"
    }
]
```
If you supply the parameter `-adsite s1`, then the following replacement object is automatically added: 
```json
[
    {
        "name": "adsite",
        "value": "s1"
    }
]
```

If you supply the parameter `-computername sql1s1u`, then the following replacement object is automatically added: 
```json
[
    {
        "name": "computername",
        "value": "sql1s1u"
    }
]
```

---
## Parameters `Variables` or `VariablesPath`
You supply `Import-DryADConfiguration` with the variables using either of the parameters `Variables` or `VariablesPath`. 
- `Variables` expects a list of replacement objects - you may have your own automation scripts that creates them
- `VariablesPath` expects a path to a json file like in the examples above 

---
## Example

```powershell
$Vars = @"
[
    {
        "name": "org",
        "value": "snake"
    },
    {
        "name": "role",
        "value": "dc"
    }
]
"@ | ConvertFrom-json
.\Import-DryADConfiguration -Variables $Vars ...

```