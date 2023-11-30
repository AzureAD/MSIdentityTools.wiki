# Update-MsIdApplicationSigningKeyThumbprint

Reference

Module: [MSIdentityTools](./)

## Synopsis

Update a Service Princpal's preferredTokenSigningKeyThumbprint to the specified certificate thumbprint

## Syntax

### Default 

```powershell
Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <string> [-Tenant <Object>] [-KeyThumbprint <string>] [-Default] [<CommonParameters>]
```

## Description

Update a Service Princpal's preferredTokenSigningKeyThumbprint to the specified certificate thumbprint
For more information on Microsoft Identity platorm signing key rollover see https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-signing-key-rollover

## Examples

### Example 1

```powershell
Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <ApplicationId> -KeyThumbprint <Thumbprint>
```

Update Application's preferred signing key to the specified thumbprint

### Example 2

```powershell
Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <ApplicationId> -Default
```

Update Application's preferred signing key to default value null

### Example 3

```powershell
Get-MsIdSigningKeyThumbprint -Latest | Update-MsIdApplicationSigningKeyThumbprint -ApplicationId <ApplicationId>
```

Get the latest signing key thumbprint and set it as the perferred signing key on the application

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


