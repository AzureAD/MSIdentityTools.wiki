# Get-MSIDOpenIdProviderConfiguration

## Synopsis

Parse OpenId Provider Configuration and Keys

## Syntax

```powershell
Get-MSIDOpenIdProviderConfiguration [-Issuer] <uri> [-Keys] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MSIDAuthorityUri -TenantId tenant.onmicrosoft.com | Get-OpenIdProviderConfiguration
Get OpenId Provider Configuration for a specific Microsoft organizational tenant (Azure AD).
```

### Example 2

```powershell
Get-MSIDAuthorityUri -TenantId tenant.onmicrosoft.com | Get-OpenIdProviderConfiguration -Keys
Get public keys for OpenId Provider for a specific Microsoft organizational tenant (Azure AD).
```

### Example 3

```powershell
Get-MSIDAuthorityUri -Msa | Get-OpenIdProviderConfiguration
Get OpenId Provider Configuration for Microsoft consumer accounts (MSA).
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


