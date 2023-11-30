# Get-MsIdServicePrincipalIdByAppId

Reference

Module: [MSIdentityTools](./)

## Synopsis

Lookup Service Principal by AppId

## Syntax

```powershell
Get-MsIdServicePrincipalIdByAppId [-AppId] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdServicePrincipalIdByAppId 10000000-0000-0000-0000-000000000001
```

Return the service principal id matching appId, 10000000-0000-0000-0000-000000000001.

## Parameters

### -AppId

    AppID of the Service Principal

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


