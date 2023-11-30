# ConvertFrom-MsIdAadcSourceAnchor

Reference

Module: [MSIdentityTools](./)

## Synopsis

Convert Azure AD Connect metaverse object sourceAnchor or Azure AD ImmutableId to sourceGuid.

## Syntax

```powershell
ConvertFrom-MsIdAadcSourceAnchor [-InputObject] <string> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
ConvertFrom-MsIdAadcSourceAnchor 'AAAAAAAAAAAAAAAAAAAAAA=='
```

Convert Azure AD Connect metaverse object sourceAnchor base64 format to sourceGuid.

### Example 2

```powershell
ConvertFrom-MsIdAadcSourceAnchor '00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00'
```

Convert Azure AD Connect metaverse object sourceAnchor hex format to sourceGuid.

## Parameters

### -InputObject

    Azure AD Connect metaverse object sourceAnchor.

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
System.Guid
```

```
System.String
```

## Aliases

- ConvertFrom-MsIdAzureAdImmutableId


