# Get-MsIdAdfsSampleApp

Reference

Module: [MSIdentityTools](./)

## Synopsis

Returns the list of availabe sample AD FS relyng party trust applications available in this module. These applications do NOT use real endpoints and are meant to be used as test applications.

## Syntax

```powershell
Get-MsIdAdfsSampleApp [[-Name] <string>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdAdfsSampleApps
```

Get the full list of sample AD FS apps.

### Example 2

```powershell
Get-MsIdAdfsSampleApps SampleAppName
```

Get only SampleAppName sample AD FS app (replace SampleAppName by one of the available apps).

## Parameters

### -Name

    Sample applications name

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

## Outputs

```
System.Object[]
```


