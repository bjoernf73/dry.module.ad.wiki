All objects that you define in your json configuration files must have a scope. The possible scopes are 
- domain
- site
- computer
---
## `"scope": "domain"`
Probably, most objects in your config will use the `domain` scope. The `domain` scope is what you will use objects that are domain-specific. 

Domain-specific means that the object contains references to your domain. An example may be a GPO that references a domain group that must be *migrated* if the GPO is exported, and imported into a different domain.

However, you will also use the domain-scope on *scope-neutral* objects - objects that have no need for a scope. For instance, you have a GPO that enables TLS1.2 on Secure Channel, and no other settings. Regardless of which domain you import the GPO to, the GPO is basically identical, and there is no need to migrate anything. As such, the GPO is *scope-neutral*, and you would give it a `"scope": "domain"`. 

---

## `"scope": "site"`
The `site` scope is used on configurations that you want to repeat for every site in your domain. For instance, you may have delegated administration of all, or some, of a site's servers, to specific people. You may then define site-specific groups for membership in each site's servers' local Administrators-group: 
```json
{
    "groupname": "Right.Administrators.Member.###SiteName###",
    "alias": "Rights-OS",
    "scope": "site",
    "grouptype": "domainlocal",
    "member": [ 
        "Role.SiteAdmins.###SiteName###"
    ]
}
```
The group `Right.Administrators.Member.###SiteName###`, being a site-scoped group, will become a unique group for each site, so for the sites `S1` and `S2`, you get the groups 
- Right.Administrators.Member.S1
- Right.Administrators.Member.S2

Those groups may now be used in site-scoped GPOs to populate the local Administrators groups on each site's servers. Or you may have dynamic DSC configurations that uses those groups to do their thing.  

## `"scope": "computer"`
The `computer` scope works basically the same way as the `site`-scope - but is for configuations that you want to repeat for every computer instance. This is not to say that the configuration should be run for *every computer object in your domain* - you would only use this feature on *roles* that happen to, for instance, require delegation of rights on a specific instance of the role. 

Let's say you have an SQL Server role. One instance is used for a particular application at a site. You want to delegate sysadmin role on that SQL instance     to the application developer, so she can run her own queries (and take some workload off of you). You don't want to use the site-scope, because that would give the application developer access to every SQL instance on that site, including the HR-system that happens to live on that site too. 

Seeing this, you have identified the need to delegate rights down to the instance level on the SQL Server role. You may of course resolve this need ad-hoc, but as time goes by, and you encounter multiple similar needs, that may become messy, and time consuming to manage.

To resolve the issue once and for all, you put it code - and make the SQL Sever role use the `computer` scope:
```json
{
    "groupname": "Right.SQL.SysAdmins.Member.###ComputerName###",
    "alias": "Rights-SVC",
    "scope": "computer",
    "grouptype": "domainlocal",
    "member": [ 
        "Role.SQL.SysAdmins.###ComputerName###"
    ]
}
```
The group `Right.SQL.SysAdmins.Member.###ComputerName###`, being a computer-scoped group, will become a unique group for each computer object for which the configuration is run, so for the SQL Servers `SQL01` and `SQL02`, you get the groups 
- Right.SQL.SysAdmins.Member.SQL01
- Right.SQL.SysAdmins.Member.SQL02

A configuration set that contains `computer`-scoped configurations should be run for each instance of a role that you deploy (the DryDeploy-project ensures this) 
