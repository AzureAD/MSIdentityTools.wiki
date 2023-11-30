# Show-MsIdSamlToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Show Saml Security Token decoded in Web Browser using diagnostic web app.

## Syntax

```powershell
Show-MsIdSamlToken [-Tokens] <string[]> [-SamlEndpoint <string>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Show-MsIdSamlToken 'Base64String'
```

Show Saml Security Token decoded in Web Browser.

## Parameters

### -Tokens

    SAML Security Token

```yaml
Type: String[]
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -SamlEndpoint

    URL Endpoint to send SAML Security Token

```yaml
Type: String
Required: false
Default value: https://adfshelp.microsoft.com/ClaimsXray/TokenResponse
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


