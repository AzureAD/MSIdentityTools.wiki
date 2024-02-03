# Export-MsIdAppConsentGrantReport

Reference

Module: [MSIdentityTools](./)

## Synopsis

Lists and categorizes privilege for delegated permissions (OAuth2PermissionGrants) and application permissions (AppRoleAssignments).
NOTE: This cmdlet can take many hours to run on large tenants.

## Syntax

### Excel 

```powershell
Export-MsIdAppConsentGrantReport [-ExcelWorkbookPath] <string> [[-ReportOutputType] <string>] [-PermissionsTableCsvPath <string>] [-ThrottleLimit <int>] [<CommonParameters>]
```

### PowerShell 

```powershell
Export-MsIdAppConsentGrantReport [[-ReportOutputType] <string>] [-PermissionsTableCsvPath <string>] [-ThrottleLimit <int>] [<CommonParameters>]
```

## Description

This cmdlet requires the `ImportExcel` module to be installed if you use the `-ReportOutputType ExcelWorkbook` parameter.

## Examples

### Example 1

```powershell
Install-Module ImportExcel
PS > Connect-MgGragh -Scopes Directory.Read.All
PS > Export-MsIdAppConsentGrantReport -ReportOutputType ExcelWorkbook -ExcelWorkbookPath .\report.xlsx
```

Output a report in Excel format

### Example 2

```powershell
Export-MsIdAppConsentGrantReport -ReportOutputType ExcelWorkbook -ExcelWorkbookPath .\report.xlsx -PermissionsTableCsvPath .\table.csv
```

Output a report in Excel format and specify a local path for a customized CSV containing consent privilege categorizations

### Example 3

```powershell
$appConsent = Export-MsIdAppConsentGrantReport -ReportOutputType PowerShellObjects
```

Return the resuls as hashtable for processing or exporting to other formats like csv or json.

### Example 4

```powershell
Export-MsIdAppConsentGrantReport -ExcelWorkbookPath .\report.xlsx -ThrottleLimit 5
```

Increase the throttle limit to speed things up or reduce if you are getting throttling errors. Default is 10

## Parameters

### -ExcelWorkbookPath

    Output file location for Excel Workbook

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -ReportOutputType

    Output type for the report.

```yaml
Type: String
Required: false
Default value: ExcelWorkbook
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

### -ThrottleLimit

    The number of parallel threads to use when calling the Microsoft Graph API. Default is 10.

```yaml
Type: Int32
Required: false
Default value: 10
Accept pipeline input: false
Accept wildcard characters: false
```


