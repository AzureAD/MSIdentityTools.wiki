# Get-MsIdSamlFederationMetadata

Reference

Module: [MSIdentityTools](./)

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

Get SAML or WS-Fed Federation Metadata for a specific Microsoft tenant.

### Example 2

```powershell
Get-MsIdAuthorityUri -TenantId tenant.onmicrosoft.com -AppType 'Saml' | Get-MsIdSamlFederationMetadata -AppId 00000000-0000-0000-0000-000000000000
```

Get SAML or WS-Fed Federation Metadata for a specific application within a specific Microsoft tenant.

### Example 3

```powershell
Get-MsIdSamlFederationMetadata 'https://adfs.contoso.com'
```

Get SAML or WS-Fed Federation Metadata for an ADFS farm.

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


