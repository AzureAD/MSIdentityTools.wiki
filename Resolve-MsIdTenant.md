# Resolve-MsIdTenant

Reference

Module: [MSIdentityTools](./)

## Synopsis

Resolve TenantId or DomainName to an Azure AD Tenant

## Syntax

### Parameter Set 1 (Default)

```powershell
Resolve-MsIdTenant [-TenantValue] <string[]> [[-Environment] <string>] [-SkipOidcMetadataEndPoint] [<CommonParameters>]
```

## Description

Resolves TenantID or DomainName values to an Azure AD tenant to retrieve metadata about the tenant when resolved

## Examples

### Example 1

```powershell
Resolve-MsIdTenant -Tenant example.com
```

Resolve tenant example.com

### Example 2

```powershell
Resolve-MsIdTenant -TenantId c19543f3-d36c-435c-ad33-18f11b8c1a15
```

Resolve tenant guid c19543f3-d36c-435c-ad33-18f11b8c1a15

### Example 3

```powershell
Resolve-MsIdTenant -Tenant "example.com","c19543f3-d36c-435c-ad33-18f11b8c1a15"
```

Resolve tenant domain, example.com, and tenant guid, c19543f3-d36c-435c-ad33-18f11b8c1a15.

### Example 4

```powershell
$DomainList = get-content .\DomainList.txt
Resolve-MsIdTenant -Tenant $DomainList
```

Resolve tenants in DomainList.txt

## Parameters

### -TenantValue

    The TenantId in GUID Format or TenantDomainName in DNS Name format to attempt to resolve to Azure AD tenant

```yaml
Type: String[]
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```

### -Environment

    Environment to Resolve Azure AD Tenant In (Global, USGov, China, USGovDoD, Germany)

```yaml
Type: String
Required: false
Default value: Global
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```

### -SkipOidcMetadataEndPoint

    Include resolving the value to an Azure AD tenant by the OIDC Metadata endpoint

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

## Outputs

```
System.String
```


