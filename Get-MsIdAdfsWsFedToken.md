# Get-MsIdAdfsWsFedToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Initiates a Ws-Fed logon request to and AD FS server to generate log activity and returns the user token.

## Syntax

```powershell
Get-MsIdAdfsWsFedToken [-WtRealm] <string> -HostName <string> [-Credential <pscredential>] [<CommonParameters>]
```

## Description

This command will generate log activity on the ADFS server, by requesting a Ws-Fed token using the windows or forms authentication.

## Examples

### Example 1

```powershell
Get-MsIdAdfsWsFedToken urn:federation:MicrosoftOnline -HostName adfs.contoso.com
```

Sign in to an application on an AD FS server using logged user credentials using the Ws-Fed protocol.

### Example 2

```powershell
$credential = Get-Credential
PS > Get-MsIdAdfsWsFedToken urn:federation:MicrosoftOnline -HostName adfs.contoso.com
```

Sign in  to an application on an AD FS server using credentials provided by the user using the Ws-Fed endpoint and forms based authentication.

### Example 3

```powershell
$WsFedIdentifiers = Get-AdfsRelyingPartyTrust | where { $_.WSFedEndpoint -ne $null -and $_.Identifier -notcontains "urn:federation:MicrosoftOnline" } | foreach { $_.Identifier.Item(0) }
PS > $WsFedIdentifiers | foreach { Get-MsIdAdfsWsFedToken $_ -HostName adfs.contoso.com }
```

Get all Ws-Fed relying party trusts from the AD FS server excluding Azure AD and sign in using the logged user credentials.

## Parameters

### -WtRealm

    Enter the application identifier

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: true (ByValue, ByPropertyName)
Accept wildcard characters: false
```

### -HostName

    Enter host name for the AD FS server

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -Credential

    Provide the credential for the user to be signed in

```yaml
Type: PSCredential
Required: false
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

## Outputs

```
System.String
```


