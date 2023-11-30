# ConvertFrom-MsIdUniqueTokenIdentifier

Reference

Module: [MSIdentityTools](./)

## Synopsis

Convert Azure AD Unique Token Identifier to Request Id.

## Syntax

```powershell
ConvertFrom-MsIdUniqueTokenIdentifier [-InputObject] <string> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
ConvertFrom-MsIdUniqueTokenIdentifier 'AAAAAAAAAAAAAAAAAAAAAA'
```

Convert Azure AD Unique Token Identifier to Request Id.

### Example 2

```powershell
Get-MgBetaAuditLogSignIn -Top 1 | ConvertFrom-MsIdUniqueTokenIdentifier
```

Get a Sign-in Log Entry and Convert Azure AD Unique Token Identifier to Request Id.

## Parameters

### -InputObject

    Azure AD Unique Token Identifier

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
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


