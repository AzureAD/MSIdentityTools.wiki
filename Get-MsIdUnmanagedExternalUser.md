# Get-MsIdUnmanagedExternalUser

Reference

Module: [MSIdentityTools](./)

## Synopsis

Returns a list of all the external users in the tenant that are unmanaged (viral users).

## Syntax

### Parameter Set 1 

```powershell
Get-MsIdUnmanagedExternalUser [[-Type] <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdUnmanagedExternalUser
```

Gets a list of all the unmanaged/viral external users.

### Example 2

```powershell
Get-MsIdUnmanagedExternalUser -Type ExternalAzureADViral
```

Gets a list of all the unmanaged/viral external users. This is the same as running Get-MsIdUnmanagedExternalUser without any parameters.

### Example 3

```powershell
Get-MsIdUnmanagedExternalUser -Type MicrosoftAccount
```

Gets a list of all the external users with a personal Microsoft Account.

### Example 4

```powershell
Get-MsIdUnmanagedExternalUser -Type All
```

Gets a list of all the external users that are from an unmanaged/viral tenant or have a personal Microsoft Account.

## Parameters

### -Type

  The type of unmanaged user to return

```yaml
Type: String
Required: false
Default value: ExternalAzureADViral
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```


