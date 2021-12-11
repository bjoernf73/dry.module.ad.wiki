- Supports backup-GPOs with migration tables 
- Supports the *auto-migrating* json-GPOs (requires access to the GPOManagement module which is not openly available).
---
## GPO import configurations
In your configuration folder (that's where your json-files are), create a folder `gpo_imports`, and put each GPO to import in that folder. Backup-GPOs should be put in a folder with the same name as the GPO, optionally accompanied by a migration table with the same name as the GPO. So the backup-GPO **'Domain - My Domain Settings - v0r5'** that needs a migration table, would have the layout below. If a migration table is present, it will be used, if it isn't, it won't - there is no need to specify it in your `gpo_imports`-json config: 

    .\gpo_imports\Domain - My Domain Settings - v0r5\{31d96370-39cd-4aa6-bafa-798c06a3c6fc}
    .\gpo_imports\Domain - My Domain Settings - v0r5\Domain - My Domain Settings - v0r5.migtable

Your migration table may contain *replacement patterns* - see the topic of automatic string replacement in  [String Replacement and Variables](<String Replacement and Variables>). 

If you are lucky enough to have access to the GPOManagement module, put your json-gpos in the *gpo_imports* folder:

    .\gpo_imports\Domain - My Domain Settings - v0r5.json

For the GPOs to import, you must also specify each GPO to import in the `gpo_imports` json-object. If the name of the GPO should transform during import, use the property `targetname`. 

---
## Domain-scoped GPOs
GPOs with settings that do not need to migrate, will just use the domain scope `"scope": "domain"` - and you don't really need a `targetname`. For GPOs that have domain-specific migration values - for instance, they reference specific domain groups, you may use a `targetname` that contain the domain name in some form, for instance the replacement strings `###DomainNB###` or `###DomainFQDN###` 
```json
"gpo_imports": [
    {
        "name": "DOMAINNB - My Domain Settings - v1r0",
        "targetname": "###DomainNB### - My Domain Settings - v1r0",
        "type": "backup",
        "scope": "domain"
    }
]
```
This is strictly not necessary, and you may ignore it, since you would never import a GPO for a different domain into that same domain - but it may serve as reminder that the GPO contains values that needs a migration table, if an updated version is exported. 

----
## Site-scoped GPOs
However, if your GPO contains site-specific settings (hence `"scope": "site"`), `targetname` should always contain a replacement string for the AD sitename. This is because a site-scoped GPO (or any site-scoped object for that matter) only makes sense if it can be imported for multiple sites, and it's migration table contains site-specific settings:
```json
"gpo_imports": [
        {
        "name": "Site - Site Settings - v1r0",
        "type": "backup",
        "targetname": "###ADSite### - Site Settings - v1r0",
        "scope": "site"
    }
]
```
---
## Computer-scoped GPOs
If your GPO contains computer-specific settings (hence `"scope": "computer"`), `targetname` should contain a replacement string for the computername. This is because a computer-scoped GPO (or any computer-scoped object for that matter) only makes sense if it can be imported for multiple computer objects, and it's migration table contains computer-specific settings:
```json
"gpo_imports": [
    {
        "name": "COMPUTERNAME - Computer Settings - v1r0",
        "targetname": "###ComputerName### - Site Settings - v1r0",
        "type": "backup",
        "scope": "computer"
    }   
]
```
---
## Example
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
        "name": "ADSITE - Site Settings - v1r0",
        "targetname": "###ADSite### - Site Settings - v1r0",
        "type": "backup",
        "scope": "site"
    }
    {
        "name": "W10 - Computer Settings - COMPUTERNAME - v0r4",
        "targetname": "W10 - Computer Settings - ###ComputerName### - v0r4",
        "type": "json",
        "scope": "computer"
    }
]
```