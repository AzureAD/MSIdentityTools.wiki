# Show-MsIdJwtToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Show Json Web Token (JWT) decoded in Web Browser using diagnostic web app.

## Syntax

```powershell
Show-MsIdJwtToken [-Tokens] <string[]> [-OAuth2RedirectUri <uri>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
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

### -OAuth2RedirectUri

    OAuth2 Redirect Uri of test application to send Json Web Token

```yaml
Type: Uri
Required: false
Default value: https://jwt.ms/
Accept pipeline input: false
Accept wildcard characters: false
```

### -Force

    Suppress Prompts

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -WhatIf

    

```yaml
Type: SwitchParameter
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -Confirm

    

```yaml
Type: SwitchParameter
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.String
```


