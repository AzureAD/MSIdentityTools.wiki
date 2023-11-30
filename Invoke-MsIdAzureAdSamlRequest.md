# Invoke-MsIdAzureAdSamlRequest

Reference

Module: [MSIdentityTools](./)

## Synopsis

Invoke Saml Request on Azure AD.

## Syntax

```powershell
Invoke-MsIdAzureAdSamlRequest [-SamlRequest] <Object[]> [-TenantId <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
$samlRequest = New-MsIdSamlRequest -Issuer 'urn:microsoft:adfs:claimsxray'
PS > Invoke-MsIdAzureAdSamlRequest $samlRequest.OuterXml
```

Create new Saml Request for Claims X-Ray and Invoke on Azure AD.

## Parameters

### -SamlRequest

    SAML Request

```yaml
Type: Object[]
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -TenantId

    Azure AD Tenant Id

```yaml
Type: String
Required: false
Default value: common
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.String
```


