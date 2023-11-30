# Find-MsIdUnprotectedUsersWithAdminRoles

Reference

Module: [MSIdentityTools](./)

## Synopsis

Find Users with Admin Roles that are not registered for MFA

## Syntax

```powershell
Find-MsIdUnprotectedUsersWithAdminRoles [-IncludeSignIns] [<CommonParameters>]
```

## Description

Find Users with Admin Roles that are not registered for MFA by evaluating their authentication methods registered for MFA and their sign-in activity.

## Examples

### Example 1

```powershell
Find-MsIdUnprotectedUsersWithAdminRoles
```

Enumerate users with role assignments

### Example 2

```powershell
Find-MsIdUnprotectedUsersWithAdminRoles -includeSignIns:$false
```

Enumerate users with role assignments including their sign in activity

## Parameters

### -IncludeSignIns

    Include Sign In log activity -  Note this can cause the query to run slower in larger active environments

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

## Outputs

```
System.String
```


