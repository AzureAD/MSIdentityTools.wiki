# Get-MsIdAzureIpRange

Reference

Module: [MSIdentityTools](./)

## Synopsis

Get list of IP ranges for Azure

## Syntax

### ById (Default)

```powershell
Get-MsIdAzureIpRange [[-Cloud] <string>] [[-Region] <string>] [[-ServiceTag] <string>] [-ForceRefresh] [<CommonParameters>]
```

### AllServiceTagsAndRegions 

```powershell
Get-MsIdAzureIpRange [[-Cloud] <string>] [-AllServiceTagsAndRegions] [-ForceRefresh] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdAzureIpRange -AllServiceTagsAndRegions
```

Get list of IP ranges for Azure Public cloud catagorized by Service Tag and Region.

### Example 2

```powershell
Get-MsIdAzureIpRange -ServiceTag AzureActiveDirectory
```

Get list of IP ranges for Azure Active Directory in Azure Public Cloud.

### Example 3

```powershell
Get-MsIdAzureIpRange -Region WestUS
```

Get list of IP ranges for West US region of Azure Public Cloud.

### Example 4

```powershell
Get-MsIdAzureIpRange -Cloud China -Region ChinaEast -ServiceTag Storage
```

Get list of IP ranges for Storage in ChinaEast region of Azure China Cloud.

## Parameters

### -Cloud

    Name of Azure Cloud. Valid values are: Public, Government, Germany, China

```yaml
Type: String
Required: false
Default value: Public
Accept pipeline input: false
Accept wildcard characters: false
```

### -Region

    Name of Region. Use AllServiceTagsAndRegions parameter to see valid regions.
Default Cloud parameter value
Default ServiceTag parameter value
$StartPosition = $host.UI.RawUI.CursorPosition
Write-Host '...' -NoNewline
$AllServiceTagsAndRegions.values.properties.region | Select-Object -Unique | Where-Object { $_ }
| ForEach-Object {$_}
$host.UI.RawUI.CursorPosition = $StartPosition
Write-Host ('   ') -NoNewline

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -ServiceTag

    Name of Service Tag. Use AllServiceTagsAndRegions parameter to see valid service tags.
Default Cloud parameter value
Default Region parameter value
Write-Host '...' -NoNewline
$AllServiceTagsAndRegions.values.properties.region | Select-Object -Unique | Where-Object { $_ }
| ForEach-Object {$_}

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -AllServiceTagsAndRegions

    List all IP ranges catagorized by Service Tag and Region.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -ForceRefresh

    Bypass cache and download data again.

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

## Outputs

```
System.Management.Automation.PSObject
```

```
System.String[]
```


