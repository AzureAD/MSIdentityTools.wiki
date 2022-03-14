# Show-MsIdSamlToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Show Saml Security Token decoded in Web Browser.

## Syntax

```powershell
Show-MsIdSamlToken [-Tokens] <string[]> [-SamlEndpoint <string>] [<CommonParameters>]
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

## Inputs

```
System.String
```


