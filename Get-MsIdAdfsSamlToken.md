# Get-MsIdAdfsSamlToken

Reference

Module: [MSIdentityTools](./)

## Synopsis

Initiates a SAML logon request to and AD FS server to generate log activity and returns the user token.

## Syntax

```powershell
Get-MsIdAdfsSamlToken [-Issuer] <string> -HostName <string> [-Credential <pscredential>] [<CommonParameters>]
```

## Description

This command will generate log activity on the ADFS server, by requesting a SAML token using Windows or forms authentication.

## Examples

### Example 1

```powershell
Get-MsIdAdfsSamlToken urn:microsoft:adfs:claimsxray -HostName adfs.contoso.com
```

Sign in to an application on an AD FS server using logged user credentials using the SAML protocol.

### Example 2

```powershell
$credential = Get-Credential
PS > Get-MsIdAdfsSamlToken urn:microsoft:adfs:claimsxray -HostName adfs.contoso.com
```

Sign in  to an application on an AD FS server using credentials provided by the user using the SAML endpoint and forms based authentication.

### Example 3

```powershell
$SamlIdentifiers =  Get-AdfsRelyingPartyTrust | where { $_.WSFedEndpoint -eq $null } | foreach { $_.Identifier.Item(0) }
PS > $SamlIdentifiers | foreach { Get-MsIdAdfsSamlToken $_ -HostName adfs.contoso.com }
```

Get all SAML relying party trusts from the AD FS server and sign in using the logged user credentials.

## Parameters

### -Issuer

    Application identifier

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


