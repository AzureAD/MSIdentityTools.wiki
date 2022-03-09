# Update-MsIdApplicationSigningKeyThumbprint

## Synopsis

Update a Service Princpal's preferredTokenSigningKeyThumbprint to the specified certificate thumbprint

## Syntax

### Default 

```powershell
Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <string> [-Tenant <Object>] [-KeyThumbprint <string>] [-Default] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <ApplicationId> -KeyThumbprint <Thumbprint>
```

### Example 2

```powershell
Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <ApplicationId> -Default
```

### Example 3

```powershell
Get-MsIdSigningKeyThumbprint -Latest | Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <ApplicationId>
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

### -ApplicationId

  Application ID

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -KeyThumbprint

  Thumbprint of certificate

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -Default

  Return preferredTokenSigningKeyThumbprint to default value

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```


