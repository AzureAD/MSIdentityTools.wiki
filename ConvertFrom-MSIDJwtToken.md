# ConvertFrom-MSIDJwtToken

## Synopsis

Convert Msft Identity token structure to PowerShell object.

## Syntax

```powershell
ConvertFrom-MSIDJwtToken [-Tokens] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
ConvertFrom-MSIDJwtToken $OpenIdConnectToken
Convert OAuth Id Token JWS to PowerShell object.
```

### Example 2

```powershell
ConvertFrom-MSIDJwtToken $AccessToken
Convert OAuth Access Token JWS to PowerShell object.
```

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


