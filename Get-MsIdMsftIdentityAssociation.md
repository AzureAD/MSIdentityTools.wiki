# Get-MsIdMsftIdentityAssociation

## Synopsis

Parse Microsoft Identity Association Configuration for a Public Domain (such as published apps)

## Syntax

```powershell
Get-MsIdMsftIdentityAssociation [-Publisher] <uri> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdMsftIdentityAssociation https://contoso.com/
```

## Parameters

### -Publisher

  Publisher Domain. For example: https://contoso.com/

```yaml
Type: Uri
Required: true
Default value: None
Accept pipeline input: true (ByValue)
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


