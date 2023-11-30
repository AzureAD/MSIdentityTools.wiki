# New-MsIdWsTrustRequest

Reference

Module: [MSIdentityTools](./)

## Synopsis

Create a WS-Trust request.

## Syntax

```powershell
New-MsIdWsTrustRequest [-Identifier] <string> -Endpoint <string> [-Credential <pscredential>] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
New-MsIdWsTrustRequest urn:federation:MicrosoftOnline -Endpoint https://adfs.contoso.com/adfs/services/trust/2005/windowstransport
```

Create a Ws-Trust request for the application urn:federation:MicrosoftOnline.

## Parameters

### -Identifier

    Application identifier

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: true (ByValue)
Accept wildcard characters: false
```

### -Endpoint

    Host name for the AD FS server

```yaml
Type: String
Required: true
Default value: None
Accept pipeline input: false
Accept wildcard characters: false
```

### -Credential

    Credential for the user to be signed in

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


