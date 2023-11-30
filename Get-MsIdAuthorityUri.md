# Get-MsIdAuthorityUri

Reference

Module: [MSIdentityTools](./)

## Synopsis

Build Microsoft Identity Provider Authority URI

## Syntax

### Common (Default)

```powershell
Get-MsIdAuthorityUri [-TenantName <string>] [-TenantId <string>] [-AppType <string>] [-OAuth2EndpointVersion <string>] [<CommonParameters>]
```

### AzureAd 

```powershell
Get-MsIdAuthorityUri -AzureAd [-TenantName <string>] [-TenantId <string>] [-AppType <string>] [-OAuth2EndpointVersion <string>] [<CommonParameters>]
```

### AzureAdB2c 

```powershell
Get-MsIdAuthorityUri -AzureAdB2c -TenantName <string> -Policy <string> [-TenantId <string>] [-AppType <string>] [<CommonParameters>]
```

### Msa 

```powershell
Get-MsIdAuthorityUri -Msa [-AppType <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdAuthorityUri
```

Get common Microsoft authority URI endpoint.

### Example 2

```powershell
Get-MsIdAuthorityUri -TenantId contoso.com
```

Get Microsoft IdP authority URI endpoint for a specific organizational tenant (Azure AD).

### Example 3

```powershell
Get-MsIdAuthorityUri -AzureAd
```

Get Microsoft IdP authority URI endpoint for any organizational account (Azure AD).

### Example 4

```powershell
Get-MsIdAuthorityUri -Msa
```

Get Microsoft IdP authority URI endpoint for any Microsoft consumer account (MSA).

### Example 5

```powershell
Get-MsIdAuthorityUri -AzureAdB2c -TenantName contoso -Policy B2C_1_SignUp
```

Get Microsoft IdP authority URI endpoint for a specific organization B2C tenant (Azure AD B2C) using the B2C_1_SignUp policy.

## Parameters

### -AzureAd

    Use endpoint for organizational accounts (Azure AD).

```yaml
Type: SwitchParameter
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -AzureAdB2c

    Use endpoint for organizational B2C accounts (Azure AD B2C).

```yaml
Type: SwitchParameter
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -Msa

    Use endpoint for Microsoft consumer accounts (MSA).

```yaml
Type: SwitchParameter
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -TenantName

    Name of Azure AD tenant. For example: <TenantName>.onmicrosoft.com

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -TenantId

    Azure AD tenant GUID or verified domain name. For example: contoso.onmicrosoft.com or contoso.com

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -Policy

    Name of B2C Policy defined in Azure AD B2C tenant.

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -AppType

    Type of app integration ('OAuth2','Saml','WsFed'). 'OAuth2' is default.

```yaml
Type: String
Required: false
Default value: OAuth2
Accept pipeline input: false
Accept wildcard characters: false
```

### -OAuth2EndpointVersion

    OAuth2 endpoint version ('v1.0','v2.0'). v2.0 is default.

```yaml
Type: String
Required: false
Default value: v2.0
Accept pipeline input: false
Accept wildcard characters: false
```

## Outputs

```
System.String
```


