# Get-MsIdUnredeemedInvitedUser

Reference

Module: [MSIdentityTools](./)

## Synopsis

Retrieve Users who have not had interactive sign ins since XX days ago

## Syntax

```powershell
Get-MsIdUnredeemedInvitedUser [-InvitedBeforeDaysAgo] <int> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdUnredeemedInvitedUser -InvitedBeforeDaysAgo 30
```

Retrieve Users who have been invited but have not redeemed greater than XX days ago

## Parameters

### -InvitedBeforeDaysAgo

    External User Invited XX Days Ago

```yaml
Type: Int32
Required: true
Default value: 30
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

## Inputs

```
System.Int
```

## Outputs

```
System.String
```


