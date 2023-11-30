# Get-MsIdSigningKeyThumbprint

Reference

Module: [MSIdentityTools](./)

## Synopsis

Get signing keys used by Azure AD.

## Syntax

```powershell
Get-MsIdSigningKeyThumbprint [[-Tenant] <Object>] [[-Environment] <Object>] [[-DownloadPath] <string>] [-Latest]
```

## Examples

### Example 1

```powershell
Get-MsIdSigningKeyThumbprint
```

Get common Azure AD signing key thumbprints.

### Example 2

```powershell
Get-MsIdSigningKeyThumbprint -Tenant <tenandId>
```

Get Azure AD signing key thumbprints for the given tenant.

### Example 3

```powershell
Get-MsIdSigningKeyThumbprint -Tenant <tenandId> -Latest
```

Get the latest Azure AD signing key thumbprint for the given tenant.

### Example 4

```powershell
Get-MsIdSigningKeyThumbprint -DownloadPath C:\temp
```

Export the certificates to a folder destination.

## Parameters

### -Tenant

    Tenant ID

```yaml
Type: Object
Required: false
Default value: common
Accept pipeline input: false
Accept wildcard characters: false
```

### -Environment

    Cloud environment

```yaml
Type: Object
Required: false
Default value: prod
Accept pipeline input: false
Accept wildcard characters: false
```

### -Latest

    Return the latest certificate

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -DownloadPath

    Location to save certificate

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```


