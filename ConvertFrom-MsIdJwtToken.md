# ConvertFrom-MsIdJwtToken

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

### Example 2

```powershell
ConvertFrom-MsIdJwtToken $AccessToken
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


