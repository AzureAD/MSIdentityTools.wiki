# Get-MsIdSamlFederationMetadata

## Synopsis

Parse Federation Metadata

## Syntax

```powershell
Get-MsIdSamlFederationMetadata [-Issuer] <uri> [[-AppId] <guid>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdAuthorityUri -TenantId tenant.onmicrosoft.com -AppType 'Saml' | Get-MsIdSamlFederationMetadata
```

### Example 2

```powershell
Get-MsIdAuthorityUri -TenantId tenant.onmicrosoft.com -AppType 'Saml' | Get-MsIdSamlFederationMetadata -AppId 00000000-0000-0000-0000-000000000000
```

### Example 3

```powershell
Get-MsIdSamlFederationMetadata 'https://adfs.contoso.com'
```

## Parameters

### -Issuer

  Identity Provider Authority URI

```yaml
Type: Uri
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -AppId

  Azure AD Application Id

```yaml
Type: Guid
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.Uri
```

## Outputs

```
System.Xml.XmlDocument
```

```
System.Xml.XmlElement[]
```

## Aliases

- Get-MsIdWsFedFederationMetadata


