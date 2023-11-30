# Add-MsIdServicePrincipal

Reference

Module: [MSIdentityTools](./)

## Synopsis

Create service principal for existing application registration

## Syntax

```powershell
Add-MsIdServicePrincipal [-AppId] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Add-MsIdServicePrincipal 10000000-0000-0000-0000-000000000001
```

Create service principal for existing appId, 10000000-0000-0000-0000-000000000001.

## Parameters

### -AppId

    AppID of Application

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
System.Object
```


