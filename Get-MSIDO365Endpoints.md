# Get-MSIDO365Endpoints

## Synopsis

Get list of URLs and IP ranges for O365

## Syntax

```powershell
Get-MSIDO365Endpoints [[-Cloud] <string>] [-TenantName <string>] [-NoIPv6] [-ServiceAreas <string[]>] [-ClientRequestId <guid>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MSIDO365Endpoints
Get list of URLs and IP ranges for O365 Worldwide cloud.
```

### Example 2

```powershell
Get-MSIDO365Endpoints -Cloud China -ServiceAreas Exchange,SharePoint
Get list of URLs and IP ranges for Exchange and SharePoint in O365 China Cloud.
```

### Example 3

```powershell
Get-MSIDO365Endpoints -Cloud Worldwide -ServiceAreas Common | Where-Object id -In 54,56,59,96
Get list of URLs and IP ranges related to Azure Active Directory.
```

## Parameters

### -Cloud

  Name of O365 Cloud. Valid values are: 'Worldwide','USGovGCCHigh','USGovDoD','Germany','China'

```yaml
Type: String
Required: false
Default value: Worldwide
Accept pipeline input: false
Accept wildcard characters: false
```

### -TenantName

  Office 365 tenant name.

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -NoIPv6

  Exclude IPv6 addresses from the output

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -ServiceAreas

  Name of Service Area.

```yaml
Type: String[]
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -ClientRequestId

  Client Request Id.

```yaml
Type: Guid
Required: false
Default value: (New-Guid)
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.String
```

## Outputs

```
System.Management.Automation.PSObject
```


