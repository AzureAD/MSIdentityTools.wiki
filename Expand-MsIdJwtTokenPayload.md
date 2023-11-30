# Expand-MsIdJwtTokenPayload

Reference

Module: [MSIdentityTools](./)

## Synopsis

Extract Json Web Token (JWT) payload from JWS structure to PowerShell object.

## Syntax

```powershell
Expand-MsIdJwtTokenPayload [-Tokens] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
$MsalToken.IdToken | Expand-MsIdJwtTokenPayload
```

Extract Json Web Token (JWT) payload from JWS structure to PowerShell object.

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


