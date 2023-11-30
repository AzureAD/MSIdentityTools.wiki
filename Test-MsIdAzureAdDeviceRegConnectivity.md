# Test-MsIdAzureAdDeviceRegConnectivity

Reference

Module: [MSIdentityTools](./)

## Synopsis

Test connectivity on Windows OS for Azure AD Device Registration

## Syntax

```powershell
Test-MsIdAzureAdDeviceRegConnectivity [[-AdfsHostname] <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Test-MsIdAzureAdDeviceRegConnectivity
```

Test required hostnames

### Example 2

```powershell
Test-MsIdAzureAdDeviceRegConnectivity -AdfsHostname 'adfs.contoso.com'
```

Test required hostnames and ADFS server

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


