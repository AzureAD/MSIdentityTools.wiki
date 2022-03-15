# Get-MsIdCrossTenantAccessActivity

Reference

Module: [MSIdentityTools](./)

## Synopsis

Gets cross tenant user sign-in activity

## Syntax

```powershell
Get-MsIdCrossTenantAccessActivity [[-AccessDirection] <string>] [[-ExternalTenantId] <guid>] [-SummaryStats] [-ResolveTenantId] [<CommonParameters>]
```

## Description

Gets user sign-in activity associated with external tenants. By default, shows both connections
from local users access an external tenant (outbound), and external users accessing the local
tenant (inbound). 

Has a parameter, -AccessDirection, to further refine results, using the following values: 

  * Outboud - lists sign-in events of external tenant IDs accessed by local users
  * Inbound - list sign-in events of external tenant IDs of external users accessing local tenant

Has a parameter, -ExternalTenantId, to target a single external tenant ID.

Has a switch, -SummaryStats, to show summary statistics for each external tenant. This also works 
when targeting a single tenant. It is best to use this with Format-Table and Out-Gridview to ensure 
a table is produced.

Has a switch, -ResolvelTenantId, to return additional details on the external tenant ID.

-Verbose will give insight into the cmdlets activities.

Requires AuditLog.Read.All scope (to access logs) and CrossTenantInfo.ReadBasic.All scope 
(for -ResolveTenantId), i.e. Connect-MgGraph -Scopes AuditLog.Read.All

## Examples

### Example 1

```powershell
Get-MsIdCrossTenantAccessActivity
```

Gets all available sign-in events for external users accessing resources in the local tenant and
local users accessing resources in an external tenant.

Lists by external tenant ID.

### Example 2

```powershell
Get-MsIdCrossTenantAccessActivity -ResolveTenantId -Verbose
```

Gets all available sign-in events for external users accessing resources in the local tenant and
local users accessing resources in an external tenant.

Lists by external tenant ID. Attempts to resolve the external tenant ID GUID.

Provides verbose output for insight into the cmdlet's execution.

### Example 3

```powershell
Get-MsIdCrossTenantAccessActivity -SummaryStats | Format-Table
```

Provides a summary for sign-in information for the external tenant 3ce14667-9122-45f5-bcd4-f618957d9ba1, for both external
users accessing resources in the local tenant and local users accessing resources in an external tenant.

Use Format-Table to ensure a table is returned.

### Example 4

```powershell
Get-MsIdCrossTenantAccessActivity -ExternalTenantId 3ce14667-9122-45f5-bcd4-f618957d9ba1
```

Gets all available sign-in events for local users accessing resources in the external tenant 3ce14667-9122-45f5-bcd4-f618957d9ba1, 
and external users from tenant 3ce14667-9122-45f5-bcd4-f618957d9ba1 accessing resources in the local tenant.

Lists by targeted external tenant.

### Example 5

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Outbound
```

Gets all available sign-in events for local users accessing resources in an external tenant. 

Lists by unique external tenant.

### Example 6

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Outbound -Verbose
```

Gets all available sign-in events for local users accessing resources in an external tenant. 

Lists by unique external tenant.

Provides verbose output for insight into the cmdlet's execution.

### Example 7

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Outbound -SummaryStats -ResolveTenantId
```

Provides a summary of sign-ins for local users accessing resources in an external tenant.

Attempts to resolve the external tenant ID GUID.

### Example 8

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Outbound -ExternalTenantId 3ce14667-9122-45f5-bcd4-f618957d9ba1
```

Gets all available sign-in events for local users accessing resources in the external tenant 3ce14667-9122-45f5-bcd4-f618957d9ba1.

Lists by unique external tenant.

### Example 9

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Inbound
```

Gets all available sign-in events for external users accessing resources in the local tenant. 

Lists by unique external tenant.

### Example 10

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Inbound -Verbose
```

Gets all available sign-in events for external users accessing resources in the local tenant. 

Lists by unique external tenant.

Provides verbose output for insight into the cmdlet's execution.

### Example 11

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Inbound -SummaryStats | Out-Gridview
```

Provides a summary of sign-ins for external users accessing resources in the local tenant.

Use Out-Gridview to display a table in the Out-Gridview window.

### Example 12

```powershell
Get-MsIdCrossTenantAccessActivity -AccessDirection Inbound -ExternalTenantId 3ce14667-9122-45f5-bcd4-f618957d9ba1
```

Gets all available sign-in events for external user from external tenant 3ce14667-9122-45f5-bcd4-f618957d9ba1 accessing
resources in the local tenant.

Lists by unique external tenant.

## Parameters

### -AccessDirection

  Return events based on external tenant access direction, either 'Inbound', 'Outbound', or 'Both'

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -ExternalTenantId

  Return events for the supplied external tenant ID

```yaml
Type: Guid
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -SummaryStats

  Show summary statistics by tenant

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -ResolveTenantId

  Atemmpt to resolve the external tenant ID

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```


