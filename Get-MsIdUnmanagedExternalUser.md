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
Get-MsIdUnmanagedExternalUsers
```

Gets a list of all the unmanaged (viral) users in the tenant.

## Parameters

### -Type

  Environment to Resolve Azure AD Tenant In (Global, USGov, China, USGovDoD, Germany)

```yaml
Type: String
Required: false
Default value: ExternalAzureADViral
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```


