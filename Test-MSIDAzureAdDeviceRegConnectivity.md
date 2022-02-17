# Test-MSIDAzureAdDeviceRegConnectivity

## Synopsis

Test connectivity on Windows OS for Azure AD Device Registration

## Syntax

```powershell
Test-MSIDAzureAdDeviceRegConnectivity [[-AdfsHostname] <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Test-MSIDAzureAdDeviceRegConnectivity
Test required hostnames
```

### Example 2

```powershell
Test-MSIDAzureAdDeviceRegConnectivity -AdfsHostname 'adfs.contoso.com'
Test required hostnames and ADFS server
```

## Parameters

### -AdfsHostname

  ADFS Server

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.String
```

## Related Links

- [https://docs.microsoft.com/en-us/samples/azure-samples/testdeviceregconnectivity/testdeviceregconnectivity/](https://docs.microsoft.com/en-us/samples/azure-samples/testdeviceregconnectivity/testdeviceregconnectivity/)


