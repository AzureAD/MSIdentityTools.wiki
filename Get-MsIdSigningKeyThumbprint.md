# Get-MsIdSigningKeyThumbprint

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

### Example 2

```powershell
Get-MsIdSigningKeyThumbprint -Tenant <tenandId>
```

### Example 3

```powershell
Get-MsIdSigningKeyThumbprint -Tenant <tenandId> -Latest
```

### Example 4

```powershell
Get-MsIdSigningKeyThumbprint -DownloadPath C:\temp
```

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


