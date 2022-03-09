# ConvertFrom-MsIdAadcSourceAnchor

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

### Example 2

```powershell
ConvertFrom-MsIdAadcSourceAnchor '00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00'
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

- ConvertFrom-MsIdAzureAdImmutableId


