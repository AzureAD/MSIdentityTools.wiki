# Import-MsIdAdfsSamplePolicy

Reference

Module: [MSIdentityTools](./)

## Synopsis

Imports the 'MsId Block Off Corp and VPN' sample AD FS access control policy. This policy is meant to be used as test policy.

## Syntax

```powershell
Import-MsIdAdfsSamplePolicy [-Locations] <string[]> [[-ApplyTo] <string[]>] [<CommonParameters>]
```

## Description

Imports the 'MsId Block Off Corp and VPN' sample AD FS access control policy. Pass locations in the format of range (205.143.204.1-205.143.205.250) or CIDR (12.159.168.1/24).

This policy is meant to be used as test policy!

## Examples

### Example 1

```powershell
Import-MsIdAdfsSamplePolicy -Locations 205.143.204.1-205.143.205.250,12.159.168.1/24,12.35.175.1/26
```

Create the policy to the local AD FS server.

### Example 2

```powershell
Import-MsIdAdfsSamplePolicy -Locations 205.143.204.1-205.143.205.250 -ApplyTo App1,App2
```

Create the policy to the local AD FS server and apply it to to the list of applications.

## Parameters

### -Locations

    Network locations

```yaml
Type: String[]
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -ApplyTo

    Relying party names to apply the policy

```yaml
Type: String[]
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```


