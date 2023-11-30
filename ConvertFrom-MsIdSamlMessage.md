# ConvertFrom-MsIdSamlMessage

Reference

Module: [MSIdentityTools](./)

## Synopsis

Convert SAML Message structure to PowerShell object.

## Syntax

```powershell
ConvertFrom-MsIdSamlMessage [-InputObject] <string[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
ConvertFrom-MsIdSamlMessage 'Base64String'
```

Convert Saml Message to XML object.

## Parameters

### -InputObject

    SAML Message

```yaml
Type: String[]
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
SamlMessage : System.Xml.XmlDocument
```

## Aliases

- ConvertFrom-MsIdSamlRequest
- ConvertFrom-MsIdSamlResponse


