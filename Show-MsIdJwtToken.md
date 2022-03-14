# Show-MsIdJwtToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Show Json Web Token (JWT) decoded in Web Browser.

## Syntax

```powershell
Show-MsIdJwtToken [-Tokens] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
$MsalToken.IdToken | Show-MsIdJwtToken
```

Show OAuth IdToken JWT decoded in Web Browser.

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


