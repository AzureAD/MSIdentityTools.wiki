# ConvertFrom-MsIdJwtToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Convert Msft Identity token structure to PowerShell object.

## Syntax

```powershell
ConvertFrom-MsIdJwtToken [-Tokens] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
ConvertFrom-MsIdJwtToken $OpenIdConnectToken
```

Convert OAuth Id Token JWS to PowerShell object.

### Example 2

```powershell
ConvertFrom-MsIdJwtToken $AccessToken
```

Convert OAuth Access Token JWS to PowerShell object.

## Parameters

### -Tokens

    JSON Web Token (JWT)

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
System.Management.Automation.PSObject
```


