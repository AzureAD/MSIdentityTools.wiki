# Split-MsIdEntitlementManagementConnectedOrganization

Reference

Module: [MSIdentityTools](./)

## Synopsis

Split elements of a connectedOrganization

## Syntax

### SplitByIdentitySource (Default)

```powershell
Split-MsIdEntitlementManagementConnectedOrganization -ByIdentitySource [-ConnectedOrganization <Object[]>] [<CommonParameters>]
```

## Description

Split elements of one or more Azure AD entitlement management connected organizations, returned by Get-MgEntitlementManagementConnectedOrganization, to simplify reporting.

## Examples

### Example 1

```powershell
Get-MgEntitlementManagementConnectedOrganization -All |  Split-MsIdEntitlementManagementConnectedOrganization -ByIdentitySource | ft ConnectedOrganizationId,tenantId,domainName
```

Display one row for each identity source in all the connected organizations with the tenant id or domain name of the identity source.

## Parameters

### -ConnectedOrganization

    The connected organization.

```yaml
Type: Object[]
Required: false
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -ByIdentitySource

    Flag to indicate that the output should be split by identity source.

```yaml
Type: SwitchParameter
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
Microsoft.Graph.PowerShell.Models.MicrosoftGraphConnectedOrganization
```


