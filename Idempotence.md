This module is idempotent...with a few of caveats: You may run a configuration again and again, but:

- Objects will not be moved from actual location to specified location. For instance, the presence of a group or user is tested, but not moved if it is in the wrong place.

- If an object is already present, it's properties are not tested.

- GPOs have versions, and lower-versioned-GPO links will be replaced by higher-versioned-GPO links. Links not in the configuration set will not be removed, but their link order may be changed, as links in the configuration set will take their place.  

- Administrative Templates and NETLOGON files are always copied, replacing anything already present, but obviously not removing content that isn't overwritten.