# Get-MsIdHasMicrosoftAccount

Reference

Module: [MSIdentityTools](./)

## Synopsis

Returns true if the user's mail is a Microsoft Account

## Syntax

### Parameter Set 1 

```powershell
Get-MsIdHasMicrosoftAccount [-Mail] <string> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdHasMicrosoftAccount -Mail john@yopmail.net
```

Check if the mail address has a Microsoft account

## Parameters

### -Mail

  The email address of the external user.

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```


