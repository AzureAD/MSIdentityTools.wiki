# New-MsIdClientSecret

Reference

Module: [MSIdentityTools](./)

## Synopsis

Generate Random Client Secret for application registration or service principal in Azure AD.

## Syntax

```powershell
New-MsIdClientSecret [[-Length] <int>] [-Base64Encode] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
New-MsIdClientSecret
```

Generates a new client secret 32 characters long.

### Example 2

```powershell
New-MsIdClientSecret -Length 64 -Base64Encode
```

Generates a new client secret 64 bytes long and then base64 encodes it.

## Parameters

### -Length

    Specifies the number of random characters or bytes to generate.

```yaml
Type: Int32
Required: false
Default value: 32
Accept pipeline input: false
Accept wildcard characters: false
```

### -Base64Encode

    Generate a binary key and encode it to base64.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

## Outputs

```
System.Security.SecureString
```


