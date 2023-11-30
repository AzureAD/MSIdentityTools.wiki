# Get-MsIdGroupWithExpiration

Reference

Module: [MSIdentityTools](./)

## Synopsis

Return groups with an expiration date via lifecycle policy.

## Syntax

### DateTimeSpan (Default)

```powershell
Get-MsIdGroupWithExpiration [[-After] <datetime>] [[-Before] <datetime>] [<CommonParameters>]
```

### Days 

```powershell
Get-MsIdGroupWithExpiration [[-Days] <int>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdGroupWithExpiration | ft Id,DisplayName,ExpirationDateTime,RenewedDateTime
```

Return all groups with an expiration date.

### Example 2

```powershell
Get-MsIdGroupWithExpiration -After (Get-Date).AddDays(-30) -Before (Get-Date).AddDays(30) | ft Id,DisplayName,ExpirationDateTime,RenewedDateTime
```

Return all groups with an expiration date between 30 days before today and 30 days after today.

### Example 3

```powershell
Get-MsIdGroupWithExpiration -Days 30 | ft Id,DisplayName,ExpirationDateTime,RenewedDateTime
```

Return all groups with an expiration date between now and 30 days from now.

## Parameters

### -Days

    Numbers of days

```yaml
Type: Int32
Required: false
Default value: 0
Accept pipeline input: false
Accept wildcard characters: false
```

### -After

    Start of DateTime range

```yaml
Type: DateTime
Required: false
Default value: [datetime]::MinValue
Accept pipeline input: false
Accept wildcard characters: false
```

### -Before

    End of DateTime range

```yaml
Type: DateTime
Required: false
Default value: [datetime]::MaxValue
Accept pipeline input: false
Accept wildcard characters: false
```

## Inputs

```
None
```


