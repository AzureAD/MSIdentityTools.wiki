# Get-MsIdOpenIdProviderConfiguration

## Synopsis

Parse OpenId Provider Configuration and Keys

## Syntax

```powershell
Get-MsIdOpenIdProviderConfiguration [-Issuer] <uri> [-Keys] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdAuthorityUri -TenantId tenant.onmicrosoft.com | Get-MsIdOpenIdProviderConfiguration
```

### Example 2

```powershell
Get-MsIdAuthorityUri -TenantId tenant.onmicrosoft.com | Get-MsIdOpenIdProviderConfiguration -Keys
```

### Example 3

```powershell
Get-MsIdAuthorityUri -Msa | Get-MsIdOpenIdProviderConfiguration
```

## Parameters

### -Issuer

  Identity Provider Authority URI

```yaml
Type: Uri
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -Keys

  Return configuration keys

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
System.Uri
```

## Outputs

```
System.Management.Automation.PSObject[]
```


