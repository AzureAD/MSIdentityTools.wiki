# Get-MsIdInactiveSignInUser

Reference

Module: [MSIdentityTools](./)

## Synopsis

Retrieve Users who have not had interactive sign ins since XX days ago

## Syntax

```powershell
Get-MsIdInactiveSignInUser [-LastSignInBeforeDaysAgo] <int> [-UserType <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdInactiveSignInUser -LastSignInBeforeDaysAgo 30
```

Retrieve Users who have not signed in since 30 days ago from today

## Parameters

### -LastSignInBeforeDaysAgo

    User Last Sign In Activity is before Days ago

```yaml
Type: Int32
Required: true
Default value: 30
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -UserType

    Return results for All, Member, or Guest userTypes

```yaml
Type: String
Required: false
Default value: All
Accept pipeline input: false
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


