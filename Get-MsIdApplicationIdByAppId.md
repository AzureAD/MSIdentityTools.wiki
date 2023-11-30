# Get-MsIdApplicationIdByAppId

Reference

Module: [MSIdentityTools](./)

## Synopsis

Lookup Application Registration by AppId

## Syntax

```powershell
Get-MsIdApplicationIdByAppId [-AppId] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdApplicationIdByAppId 10000000-0000-0000-0000-000000000001
```

Return the application registration id matching appId, 10000000-0000-0000-0000-000000000001.

## Parameters

### -AppId

    AppID of the Application Registration

```yaml
Type: String[]
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

## Inputs

```
System.String
```

## Outputs

```
System.String
```


