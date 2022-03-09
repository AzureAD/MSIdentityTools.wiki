# Confirm-MsIdJwtTokenSignature

## Synopsis

Validate the digital signature for JSON Web Token.

## Syntax

```powershell
Confirm-MsIdJwtTokenSignature [-Tokens] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Confirm-MsIdJwtTokenSignature $OpenIdConnectToken
```

### Example 2

```powershell
Confirm-MsIdJwtTokenSignature $AccessToken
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
System.Boolean
```


