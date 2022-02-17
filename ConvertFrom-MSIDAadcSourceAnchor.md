# ConvertFrom-MSIDAadcSourceAnchor

## Synopsis

Convert Azure AD Connect metaverse object sourceAnchor or Azure AD ImmutableId to sourceGuid.

## Syntax

```powershell
ConvertFrom-MSIDAadcSourceAnchor [-InputObject] <string> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
ConvertFrom-MSIDAadcSourceAnchor 'AAAAAAAAAAAAAAAAAAAAAA=='
Convert Azure AD Connect metaverse object sourceAnchor base64 format to sourceGuid.
```

### Example 2

```powershell
ConvertFrom-MSIDAadcSourceAnchor '00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00'
Convert Azure AD Connect metaverse object sourceAnchor hex format to sourceGuid.
```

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

- ConvertFrom-MSIDAzureAdImmutableId


