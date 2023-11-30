# Update-MsIdGroupWritebackConfiguration

Reference

Module: [MSIdentityTools](./)

## Synopsis

Update an Azure AD cloud group settings to writeback as an AD on-premises group

## Syntax

### ObjectId (Default)

```powershell
Update-MsIdGroupWritebackConfiguration [-GroupId] <string[]> [-WriteBackEnabled] <bool> [[-WriteBackOnPremGroupType] <string>] [<CommonParameters>]
```

### GraphGroup 

```powershell
Update-MsIdGroupWritebackConfiguration [-Group] <Object[]> [-WriteBackEnabled] <bool> [[-WriteBackOnPremGroupType] <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Update-MsIdGroupWritebackConfiguration -GroupId <GroupId> -WriteBackEnabled $false
```

Disable Group Writeback for Group ID

### Example 2

```powershell
Update-MsIdGroupWritebackConfiguration -GroupId <GroupId> -WriteBackEnabled $true -WriteBackOnPremGroupType universalDistributionGroup
```

Enable Group Writeback for Group ID as universalDistributionGroup on-premises

### Example 3

```powershell
Update-MsIdGroupWritebackConfiguration -GroupId <GroupId> -WriteBackEnabled $false
```

Disable Group Writeback for Group ID

### Example 4

```powershell
Get-mggroup -filter "groupTypes/any(c:c eq 'Unified')"|Update-MsIdGroupWritebackConfiguration -WriteBackEnabled $false -verbose
```

For all M365 Groups in the tenant, set the WritebackEnabled to false to prevent them from being written back on-premises

## Parameters

### -GroupId

    Group Object ID

```yaml
Type: String[]
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```

### -Group

    Group Object

```yaml
Type: Object[]
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```

### -WriteBackEnabled

    WritebackEnabled true or false

```yaml
Type: Boolean
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -WriteBackOnPremGroupType

    On-Premises Group Type cloud group is written back as

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```


