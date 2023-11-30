# Get-MsIdProvisioningLogStatistics

Reference

Module: [MSIdentityTools](./)

## Synopsis

Get Statistics for Set of Azure AD Provisioning Logs

## Syntax

```powershell
Get-MsIdProvisioningLogStatistics [-ProvisioningLogs] <Object[]> [-SummarizeByCycleId] [-WriteToConsole] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MgAuditLogProvisioning -Filter "jobId eq '<jobId>'" | Get-MsIdProvisioningLogStatistics -SummarizeByCycleId -WriteToConsole
```

Get Statistics for Set of Azure AD Provisioning Logs

## Parameters

### -ProvisioningLogs

    Provisioning Logs

```yaml
Type: Object[]
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -SummarizeByCycleId

    Summarize Logs by CycleId

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -WriteToConsole

    Write Summary to Host Console in addition to Standard Output

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```


