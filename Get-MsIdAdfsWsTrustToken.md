# Get-MsIdAdfsWsTrustToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Initiates a Ws-Trust logon request to and AD FS server to generate log activity and returns the user token.

## Syntax

```powershell
Get-MsIdAdfsWsTrustToken [-Identifier] <string> -HostName <string> [-Credential <pscredential>] [<CommonParameters>]
```

## Description

This command will generate log activity on the ADFS server, by requesting a Ws-Trust token using the windows transport or user name mixed endpoint.

## Examples

### Example 1

```powershell
Get-MsIdAdfsWsTrustToken urn:federation:MicrosoftOnline -HostName adfs.contoso.com
```

Sign in to an application on an AD FS server using logged user credentials using the WindowsTransport endpoint.

### Example 2

```powershell
$credential = Get-Credential
PS > Get-MsIdAdfsWsTrustToken urn:federation:MicrosoftOnline -HostName adfs.contoso.com -Credential $credential
```

Sign in  to an application on an AD FS server using credentials provided by the user using the UserNameMixed endpoint.

### Example 3

```powershell
$identifiers =  Get-AdfsRelyingPartyTrust | foreach { $_.Identifier.Item(0) }
PS > $identifiers | foreach { Get-MsIdAdfsWsTrustToken $_ -HostName adfs.contoso.com }
```

Get all relying party trusts from the AD FS server and sign in using the logged user credentials.

## Parameters

### -Identifier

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


