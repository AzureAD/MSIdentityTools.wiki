# Confirm-MsIdJwtTokenSignature

Reference

Module: [MSIdentityTools](./)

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

Validate the OpenId token was signed by token issuer based on the OIDC Provider Configuration for token issuer.

### Example 2

```powershell
Confirm-MsIdJwtTokenSignature $AccessToken
```

Validate the access token was signed by token issuer based on the OIDC Provider Configuration for token issuer.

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


