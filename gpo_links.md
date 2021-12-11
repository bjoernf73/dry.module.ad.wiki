Specify a `path` or an `alias` of an OU to link a list of GPOs (`gplinks`) to, in the specified `order`.  

## Versioning
The feature recognizes GPO versions, and will replace the link of a lower-versioned-GPO with a higher-versioned-GPO automatically. 
The following GPO version formats are supported: 
- `Vn.n.n` like `v1.2.3`
- `VnRn` like `v2r5`

---
## Example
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
                "name": "WS19 - Schannel Hardening - v0r4",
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