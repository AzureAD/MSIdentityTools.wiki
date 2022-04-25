# Get-MsIdIsViralUser

Reference

Module: [MSIdentityTools](./)

## Synopsis

Returns true if the user's mail domain is a viral Azure AD tenant.

To learn more about viral tenants see [Take over an unmanaged directory as administrator in Azure Active Directory](https://docs.microsoft.com/azure/active-directory/enterprise-users/domains-admin-takeover)

## Syntax

### Parameter Set 1 

```powershell
Get-MsIdIsViralUser [-Mail] <string> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdUnmanagedExternalUsers
```

Gets a list of all the unmanaged (viral) users in the tenant.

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


