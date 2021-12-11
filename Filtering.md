Time and again it may be desirable to run only parts of a full configuration set. The module allows you to filter to achieve this. 
## Filter on `-Types`
Filter on object types via the `-Types` parameter. The parameter `-Types` takes a finite set of object types that you may tab-complete through, as they are part of a parameter validation set.   
```powershell
    Import-DryADConfiguration -Types gpo_imports,gpo_links, ...
```
---
## Filter on `-Tags`
> **_NOTE:_**  The -Tags parameter, described here, is NOT yet implemented. Here at DataBjornCorp, we have a team of 20+ primary school graduates documenting 24/7 (at rates way below the minimums), but just me developing. Sometimes they get ideas - and those ideas get into the documentation. Therefore, documentation may at times get ahead of development. DataBjornCorp, and it's massive board of directors, are forcing me to communicate to our millions of customers that the situation is under control, and that you need not worry. 

Filter on tags via the `-Tags` parameter. `Tags` is an optional property you may or may not define on any given object. `Tags` are categorizing free-text strings. Unlike `types`, it is up to the user to categorize and group objects with `tags` in a way that makes sense. Or you could skip it all together. 

Define `Tags` as an *array of strings* on any object: 
```json
{
    "groupname": "Role.AD.DomainAdmins",
    "alias": "Roles-SVC",
    "scope": "domain",
    "tags": [ 
        "AD-Service", "ServiceGroup", "ProtectedGroup" 
    ]
    ...
}
```

You may now filter on tags using the parameter `-Tags`
```powershell
Import-DryADConfiguration -Tags w10GPOs,w10Groups ...
```

---
## Combined filter

You may filter on a combination of `-Types` and `-Tags`
```powershell
    Import-DryADConfiguration -Types Groups,GPOs,GPOLinks -Tags w10GPOs,w10Groups ...
```