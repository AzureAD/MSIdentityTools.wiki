# Clear-MsIdAppConsent

Reference

Module: [MSIdentityTools](./)

## Synopsis

Remove Existing Consent to an Azure AD Service Principal.

## Syntax

### All 

```powershell
Clear-MsIdAppConsent [-ClientId] <string[]> -All [<CommonParameters>]
```

### Filtered 

```powershell
Clear-MsIdAppConsent [-ClientId] <string[]> [-PrincipalId <string[]>] [-TenantWideAdminConsent] [<CommonParameters>]
```

## Description

This command requires the MS Graph SDK PowerShell Module to have a minimum of the following consented scopes:
Application.Read.All
DelegatedPermissionGrant.ReadWrite.All

## Examples

### Example 1

```powershell
Clear-MsIdAppConsent '10000000-0000-0000-0000-000000000001' -PrincipalId '20000000-0000-0000-0000-000000000002' -IncludeTenantWideAdminConsent
```

Remove existing consent to servicePrincipal '10000000-0000-0000-0000-000000000001' by user '20000000-0000-0000-0000-000000000002'.

### Example 2

```powershell
Clear-MsIdAppConsent '10000000-0000-0000-0000-000000000001' -TenantWideAdminConsent
```

Remove tenant-wide admin consent to servicePrincipal '10000000-0000-0000-0000-000000000001'.

### Example 3

```powershell
Clear-MsIdAppConsent '10000000-0000-0000-0000-000000000001' -All
```

Remove all consent to servicePrincipal '10000000-0000-0000-0000-000000000001'.

## Parameters

### -ClientId

  AppId or ObjectId of the service principal

```yaml
Type: String[]
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -All

  Remove all existing consent to the service principal

```yaml
Type: SwitchParameter
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -PrincipalId

  Remove consent to the service principal for the specified users. Does not include Tenant-Wide Admin Consent.

```yaml
Type: String[]
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -TenantWideAdminConsent

  Remove tenant-wide admin consent to the service principal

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


