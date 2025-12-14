Time and again it may be desirable to run only parts of a full configuration set. The module allows you to filter to achieve this. 
## Filter on `-Types`
Filter on object types via the `-Types` parameter. The parameter `-Types` takes a finite set of object types that you may tab-complete through, as they are part of a parameter validation set.   
```powershell
    Import-DryADConfiguration -Types gpo_imports,gpo_links, ...
```
