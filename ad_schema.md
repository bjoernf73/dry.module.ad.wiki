Create a folder `ad_schema` at root of configuration directory. Put your *.ldf schema extensions in there. Each *.ldf must be accompanied by a json-file with the same basename as the *.ldf. For intance, to extend the schema for EndpointManager, you may have the files
```
.\ad_schema\EndpointManager.ldf
.\ad_schema\EndpointManager.json
```

*EndpointManager.json* would contain only one property, `success_string_match_count`. 
```json
{
    "success_string_match_count": 32
}
```

To get the value of `success_string_match_count`, run you config with ldifde.exe, and in the output, count the number of occurrances of the strings in `$SuccessStrings` defined below: 
```powershell 
$SuccessStrings = @(
    'Entry modified successfully.',
    'Entry already exists, entry skipped',
    'Attribute or value exists, entry skipped.',
    'The command has completed successfully'
)
```
On every successful execution of an ldf, the counts of these 4 strings will be equal. You may therefore execute it, count the occurrances, and assign that number to the `success_string_match_count` property. That will make the schema extension idempotent.