# New-MsIdSamlRequest

Reference

Module: [MSIdentityTools](./)

## Synopsis

Create New Saml Request.

## Syntax

```powershell
New-MsIdSamlRequest [-Issuer] <string> [[-AssertionConsumerServiceURL] <string>] [[-NameIDPolicyFormat] <string>] [[-RequestedAuthnContext] <string[]>] [[-RequestedAuthnContextComparison] <string>] [-IsPassive] [-ForceAuthn] [-DeflateAndEncode] [-UrlEncode] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
New-MsIdSamlRequest -Issuer 'urn:microsoft:adfs:claimsxray'
```

Create New Saml Request for Claims X-Ray.

## Parameters

### -Issuer

    Azure AD uses this attribute to populate the InResponseTo attribute of the returned response.

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: false
```

### -AssertionConsumerServiceURL

    If provided, this parameter must match the RedirectUri of the cloud service in Azure AD.

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: false
```

### -IsPassive

    If this is true, Azure AD will attempt to authenticate the user silently using the session cookie.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: false
```

### -ForceAuthn

    If true, it means that the user will be forced to re-authenticate, even if they have a valid session with Azure AD.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: false
```

### -NameIDPolicyFormat

    Tailors the name identifier in the subjects of assertions.

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: false
```

### -RequestedAuthnContext

    Specifies the authentication context requirements of authentication statements returned in response to a request or query.

```yaml
Type: String[]
Required: false
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: false
```

### -RequestedAuthnContextComparison

    Specifies the comparison method used to evaluate the requested context classes or statements, one of "exact", "minimum", "maximum", or "better".

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: false
```

### -DeflateAndEncode

    Deflate and Base64 Encode the Saml Request

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -UrlEncode

    Url Encode the Deflated and Base64 Encoded Saml Request

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.String
```

## Outputs

```
SamlMessage : System.Xml.XmlDocument, System.String
```


