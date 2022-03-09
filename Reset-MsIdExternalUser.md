# Reset-MsIdExternalUser

## Synopsis

Resets the redemption state of an external user.

## Syntax

### ObjectId (Default)

```powershell
Reset-MsIdExternalUser [-UserId] <string> [[-InviteRedirectUrl] <string>] [-SendInvitationMessage] [<CommonParameters>]
```

### GraphUser 

```powershell
Reset-MsIdExternalUser [-User] <psobject> [[-InviteRedirectUrl] <string>] [-SendInvitationMessage] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Reset-MsIdExternalUser -UserId 1468b68b-8536-4bc5-ab1f-6014175b836d
```

### Example 2

```powershell
Reset-MsIdExternalUser -UserId 1468b68b-8536-4bc5-ab1f-6014175b836d -SendInvitationMessage
```

### Example 3

```powershell
$user = Get-MgUser -Filter "startsWith(mail, 'john.doe@fabrikam.net')"
PS > Reset-MsIdExternalUser -UserId $user.Id
```

### Example 4

```powershell
$users = Get-MgUser -Filter "endsWith(mail, '@fabrikam.net')"
PS > $users | Reset-MsIdExternalUser -UserId $user.Id -SendInvitationMessage
```

### Example 5

```powershell
Get-MsIdUnmanagedExternalUser | Reset-MsIdExternalUser
```

## Parameters

### -UserId

  ObjectId of external user

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -User

  User object of external user

```yaml
Type: PSObject
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -InviteRedirectUrl

  The url to redirect the user to after they redeem the link
Defaults to My Apps page of the inviter's home tenant. https://myapps.microsoft.com?tenantId={tenantId}

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -SendInvitationMessage

  Sends an email notification to the user with the guest invitation redemption link

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```


