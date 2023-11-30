# Set-MsIdServicePrincipalVisibleInMyApps

Reference

Module: [MSIdentityTools](./)

## Synopsis

Toggles whether application service principals are visible when launching myapplications.microsoft.com (MyApps)

## Syntax

```powershell
Set-MsIdServicePrincipalVisibleInMyApps [-Visible] <bool> [-InFile] <string> [[-OutFile] <string>] [[-Top] <int>] [[-Skip] <int>] [[-Continue] <int>] [-WhatIf] [<CommonParameters>]
```

## Description

For each provided service principal ID, this cmdlet will add (or remove) the 'HideApp' tag to (or from) its list of tags.

MyApps reads this tag to determine whether to show the service principal in the UX.

-Verbose will give insight into the cmdlet's activities.

Requires Application.ReadWrite.All (to manage service principals), i.e. Connect-MgGraph -Scopes Application.ReadWrite.All

## Examples

### Example 1

```powershell
Set-MsIdServicePrincipalVisibleInMyApps -Visible $false -InFile .\sps.txt -OutFile .\output.txt -Verbose
```

Adds the 'HideApp' tag for each Service Principal listed by guid in the sps.txt file. This ensures that the app is no longer visible in the MyApps portal.

Creates a list of changed SPs, written to output.txt, at the script execution directory.

Provides verbose output to assist with monitoring.

### Example 2

```powershell
Set-MsIdServicePrincipalVisibleInMyApps -Visible $true -InFile .\sps.txt -OutFile .\output.txt -Verbose
```

Removes the 'HideApp' tag for each Service Principal listed by guid in the sps.txt file. This ensures that the app is visible in the MyApps portal.

Creates a list of changed SPs, written to output.txt, at the script execution directory.

Provides verbose output to assist with monitoring.

### Example 3

```powershell
Set-MsIdServicePrincipalVisibleInMyApps -Visible $true -InFile .\sps.txt -WhatIf
```

Removes the 'HideApp' tag for each Service Principal listed by guid in the sps.txt file. This ensures that the app is visible in the MyApps portal.

Provides a 'whatif' analysis to show what would've been updated without the -WhatIf switch.

### Example 4

```powershell
Set-MsIdServicePrincipalVisibleInMyApps -Visible $true -InFile .\sps.txt -WhatIf -Top 200
```

Removes the 'HideApp' tag for each Service Principal listed by guid in the sps.txt file. This ensures that the app is visible in the MyApps portal.

Provides a 'whatif' analysis to show what would've been updated without the -WhatIf switch. Processes 200 service principals.

## Parameters

### -Visible

    Whether to show or hide the SP. Supply $true or $false.

```yaml
Type: Boolean
Required: true
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -InFile

    A file specifying the list of SP IDs to process. Provide one guid per line with no other characters.

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -OutFile

    (Optional) The list of changed SPs is written to a file at this location for easy recovery. A default file will be generated if a path is not provided.

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -WhatIf

    (Optional) When set, shows which SPs would be changed without changing them.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -Top

    (Optional) The number of SPs to process from the list with each request. Default 100.

```yaml
Type: Int32
Required: false
Default value: 100
Accept pipeline input: false
Accept wildcard characters: false
```

### -Skip

    (Optional) Determines where in the list to begin executing.

```yaml
Type: Int32
Required: false
Default value: 0
Accept pipeline input: false
Accept wildcard characters: false
```

### -Continue

    (Optional) After a failure due to request throttling, set this to the number of inputs that were evaluated before throttling began on the previous request.

```yaml
Type: Int32
Required: false
Default value: 0
Accept pipeline input: false
Accept wildcard characters: false
```


