# Get-MsIdAzureIpRange

## Synopsis

Get list of IP ranges for Azure

## Syntax

### ById (Default)

```powershell
Get-MsIdAzureIpRange [[-Cloud] <string>] [[-Region] <string>] [[-ServiceTag] <string>] [<CommonParameters>]
```

### AllServiceTagsAndRegions 

```powershell
Get-MsIdAzureIpRange [[-Cloud] <string>] [-AllServiceTagsAndRegions] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdAzureIpRange -AllServiceTagsAndRegions
```

### Example 2

```powershell
Get-MsIdAzureIpRange -ServiceTag AzureActiveDirectory
```

### Example 3

```powershell
Get-MsIdAzureIpRange -Region WestUS
```

### Example 4

```powershell
Get-MsIdAzureIpRange -Cloud China -Region ChinaEast -ServiceTag Storage
```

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
$AllServiceTagsAndRegions.values.properties.region | Select-Object -Unique | Where-Object { $_ }
| ForEach-Object {$_}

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


