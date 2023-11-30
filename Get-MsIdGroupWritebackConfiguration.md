# Get-MsIdGroupWritebackConfiguration

Reference

Module: [MSIdentityTools](./)

## Synopsis

Gets the group writeback configuration for the group ID

## Syntax

### ObjectId (Default)

```powershell
Get-MsIdGroupWritebackConfiguration [-GroupId] <string[]> [<CommonParameters>]
```

### GraphGroup 

```powershell
Get-MsIdGroupWritebackConfiguration [-Group] <Object[]> [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdGroupWritebackConfiguration -GroupId <GroupId>
```

Get Group Writeback for Group ID

### Example 2

```powershell
Get-MsIdGroupWritebackConfiguration -Group <Group>
```

Get Group Writeback for Group

### Example 3

```powershell
Get-mggroup -filter "groupTypes/any(c:c eq 'Unified')"|Get-MsIdGroupWritebackConfiguration -verbose
```

Get the WritebackConfiguration for all M365 Groups in the tenant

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


