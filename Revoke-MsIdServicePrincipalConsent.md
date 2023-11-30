# Revoke-MsIdServicePrincipalConsent

Reference

Module: [MSIdentityTools](./)

## Synopsis

Revoke Existing Consent to an Azure AD Service Principal.

## Syntax

### Granular (Default)

```powershell
Revoke-MsIdServicePrincipalConsent [-ClientId] <string[]> [-Scope <string[]>] [-UserConsent] [-UserId <string[]>] [-AdminConsentDelegated] [-AdminConsentApplication] [<CommonParameters>]
```

### All 

```powershell
Revoke-MsIdServicePrincipalConsent [-ClientId] <string[]> -All [-Scope <string[]>] [<CommonParameters>]
```

## Description

This command requires the MS Graph SDK PowerShell Module to have a minimum of the following consented scopes:
Application.Read.All
DelegatedPermissionGrant.ReadWrite.All or AppRoleAssignment.ReadWrite.All

## Examples

### Example 1

```powershell
Revoke-MsIdServicePrincipalConsent '10000000-0000-0000-0000-000000000001' -All
```

Revoke all consent for servicePrincipal '10000000-0000-0000-0000-000000000001'.

### Example 2

```powershell
Get-MgServicePrincipal -ServicePrincipalId '10000000-0000-0000-0000-000000000001' | Revoke-MsIdServicePrincipalConsent -Scope User.Read.All -All
```

Revoke all consent of 'User.Read.All' scope for piped in servicePrincipal '10000000-0000-0000-0000-000000000001'.

### Example 3

```powershell
Revoke-MsIdServicePrincipalConsent '10000000-0000-0000-0000-000000000001' -UserId '20000000-0000-0000-0000-000000000002'
```

Revoke existing consent for servicePrincipal '10000000-0000-0000-0000-000000000001' by user '20000000-0000-0000-0000-000000000002'.

### Example 4

```powershell
Revoke-MsIdServicePrincipalConsent '10000000-0000-0000-0000-000000000001' -Scope User.Read.All -UserConsent -AdminConsentDelegated
```

Revoke 'User.Read.All' scope from all user consent and tenant-wide admin consent of delegated permissions for servicePrincipal '10000000-0000-0000-0000-000000000001'.

### Example 5

```powershell
Revoke-MsIdServicePrincipalConsent '10000000-0000-0000-0000-000000000001' -Scope 'User.Read.All','User.ReadWrite.All' -AdminConsentApplication
```

Revoke 'User.Read.All' scope from tenant-wide admin consent of application permissions for servicePrincipal '10000000-0000-0000-0000-000000000001'.

## Parameters

### -ClientId

    AppId or ObjectId of service principal

```yaml
Type: String[]
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```

### -Scope

    Limit which scopes are cleared to specified list

```yaml
Type: String[]
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -All

    Revoke all existing consent for service principal

```yaml
Type: SwitchParameter
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -UserConsent

    Revoke user consent for service principal

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -UserId

    Revoke user consent for service principal for specified users

```yaml
Type: String[]
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -AdminConsentDelegated

    Revoke tenant-wide admin consent of user delegated permissions for service principal

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -AdminConsentApplication

    Revoke tenant-wide admin consent of application permissions for service principal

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

## Aliases

- Revoke-MsIdApplicationConsent


