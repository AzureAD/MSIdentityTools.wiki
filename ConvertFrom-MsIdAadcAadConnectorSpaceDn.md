# ConvertFrom-MsIdAadcAadConnectorSpaceDn

Reference

Module: [MSIdentityTools](./)

## Synopsis

Convert Azure AD connector space object Distinguished Name (DN) in AAD Connect

## Syntax

```powershell
ConvertFrom-MsIdAadcAadConnectorSpaceDn [-InputObject] <string> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
ConvertFrom-MsIdAadcAadConnectorSpaceDn 'CN={414141414141414141414141414141414141414141413D3D}'
```

Convert Azure AD connector space object DN in AAD Connect to sourceAnchor and sourceGuid.

### Example 2

```powershell
'CN={4F626A656374547970655F30303030303030302D303030302D303030302D303030302D303030303030303030303030}' | ConvertFrom-MsIdAadcAadConnectorSpaceDn
```

Convert Azure AD connector space object DN in AAD Connect to cloudAnchor and cloudGuid.

## Parameters

### -InputObject

    Azure AD Connector Space DN from AAD Connect

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: true (ByValue)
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


