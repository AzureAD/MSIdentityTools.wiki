# Resolve-MsIdAzureIpAddress

Reference

Module: [MSIdentityTools](./)

## Synopsis

Lookup Azure IP address for Azure Cloud, Region, and Service Tag.

## Syntax

### InputObject 

```powershell
Resolve-MsIdAzureIpAddress [-InputObjects] <Object[]> [<CommonParameters>]
```

### IpAddress 

```powershell
Resolve-MsIdAzureIpAddress [-IpAddresses] <ipaddress[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
$IpAddress = Resolve-DnsName login.microsoftonline.com | Where-Object QueryType -eq A | Select-Object -First 1 -ExpandProperty IPAddress
PS > Resolve-MsIdAzureIpAddress $IpAddress
```

Lookup Azure IP address for Azure Cloud, Region, and Service Tag.

### Example 2

```powershell
Resolve-MsIdAzureIpAddress graph.microsoft.com
```

Lookup Azure IP address for Azure Cloud, Region, and Service Tag.

## Parameters

### -InputObjects

  DNS Name or IP Address

```yaml
Type: Object[]
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -IpAddresses

  IP Address of Azure Service

```yaml
Type: IPAddress[]
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.String
System.Net.IPAddress
```

## Outputs

```
System.Management.Automation.PSObject
```


