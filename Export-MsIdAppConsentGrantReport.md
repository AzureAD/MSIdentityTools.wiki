# Export-MsIdAppConsentGrantReport

Reference

Module: [MSIdentityTools](./)

## Synopsis

Lists and categorizes privilege for delegated permissions (OAuth2PermissionGrants) and application permissions (AppRoleAssignments).

## Syntax

### Download Permissions Table Data (Default)

```powershell
Export-MsIdAppConsentGrantReport [-ReportOutputType <string>] [-ExcelWorkbookPath <string>] [-PermissionsTableCsvPath <string>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Excel Workbook Output 

```powershell
Export-MsIdAppConsentGrantReport [-ReportOutputType <string>] [-ExcelWorkbookPath <string>] [-PermissionsTableCsvPath <string>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This cmdlet requires the ImportExcel module to be installed.
This module can be installed from the PowerShell Gallery with the following command:

Install-Module ImportExcel

## Examples

### Example 1

```powershell
Install-Module ImportExcel
```

PS > Connect-MgGragh -Scopes Application.Read.All

PS > Export-MsIdAppConsentGrantReport -ReportOutputType ExcelWorkbook -ExcelWorkbookPath .\report.xlsx

Output a report in Excel format

### Example 2

```powershell
Export-MsIdAppConsentGrantReport -ReportOutputType ExcelWorkbook -ExcelWorkbookPath .\report.xlsx -PermissionsTableCsvPath .\table.csv
```

Output a report in Excel format and specify a local path for a customized CSV containing consent privilege categorizations

## Parameters

### -ReportOutputType

    Output type for the report.

```yaml
Type: String
Required: false
Default value: ExcelWorkbook
Accept pipeline input: false
Accept wildcard characters: false
```

### -ExcelWorkbookPath

    Output file location for Excel Workbook

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -PermissionsTableCsvPath

    Path to CSV file for Permissions Table
If not provided the default table will be downloaded from GitHub https://raw.githubusercontent.com/AzureAD/MSIdentityTools/main/assets/aadconsentgrantpermissiontable.csv

```yaml
Type: String
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -WhatIf

    

```yaml
Type: SwitchParameter
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -Confirm

    

```yaml
Type: SwitchParameter
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

## Outputs

```
System.String
```


