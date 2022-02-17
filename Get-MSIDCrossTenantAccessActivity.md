# Get-MSIDCrossTenantAccessActivity

## Synopsis

Gets cross tenant user sign-in activity

## Syntax

```powershell
Get-MSIDCrossTenantAccessActivity [[-AccessDirection] <string>] [[-ExternalTenantId] <guid>] [-SummaryStats] [-ResolveTenantId] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MSIDCrossTenantAccessActivity
```

### Example 2

```powershell
Get-MSIDCrossTenantAccessActivity -ResolveTenantId -Verbose
```

### Example 3

```powershell
Get-MSIDCrossTenantAccessActivity -SummaryStats | Format-Table
```

### Example 4

```powershell
Get-MSIDCrossTenantAccessActivity -ExternalTenantId 3ce14667-9122-45f5-bcd4-f618957d9ba1
```

### Example 5

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Outbound
```

### Example 6

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Outbound -Verbose
```

### Example 7

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Outbound -SummaryStats -ResolveTenantId
```

### Example 8

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Outbound -ExternalTenantId 3ce14667-9122-45f5-bcd4-f618957d9ba1
```

### Example 9

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Inbound
```

### Example 10

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Inbound -Verbose
```

### Example 11

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Inbound -SummaryStats | Out-Gridview
```

### Example 12

```powershell
Get-MSIDCrossTenantAccessActivity -AccessDirection Inbound -ExternalTenantId 3ce14667-9122-45f5-bcd4-f618957d9ba1
```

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


