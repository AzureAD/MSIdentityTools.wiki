# Import-MsIdAdfsSampleApp

Reference

Module: [MSIdentityTools](./)

## Synopsis

Imports a list availabe sample AD FS relyng party trust applications available in this module, the list is created by the Get-MsIdAdfsSampleApps cmdlet. These applications do NOT use real endpoints and are meant to be used as test applications.

## Syntax

```powershell
Import-MsIdAdfsSampleApp [-Application] <Object[]> [-NamePreffix <string>] [-Force] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Get-MsIdAdfsSampleApp | Import-MsIdAdfsSampleApp
```

Import the full list of sample AD FS apps to the local AD FS server.

### Example 2

```powershell
Get-MsIdAdfsSampleApp | Import-MsIdAdfsSampleApp -NamePreffix 'MsId '
```

Import the full list of sample AD FS apps to the local AD FS server, adding the MsId prefix to the app name.

### Example 3

```powershell
Get-MsIdAdfsSampleApp SampleAppName | Import-MsIdAdfsSampleApp
```

Import only the SampleAppName sample AD FS app to the local AD FS server (replace SampleAppName by one of the available apps).

## Parameters

### -Application

    Application identifier

```yaml
Type: Object[]
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```

### -NamePreffix

    Name prefix for the AD FS relying party

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -Force

    Apply sample app default parameters to existing apps

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```


