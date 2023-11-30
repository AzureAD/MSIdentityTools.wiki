# Set-MsIdWindowsTlsSettings

Reference

Module: [MSIdentityTools](./)

## Synopsis

Set TLS settings on Windows OS to use more secure TLS protocols.

## Syntax

```powershell
Set-MsIdWindowsTlsSettings [-DotNetFwUseSystemDefault] [-DotNetFwUseStrongCrypto] [-IEDisableLegacySecurityProtocols] [-DisableClientLegacyTlsVersions] [<CommonParameters>]
```

## Examples

### Example 1

```powershell
Set-MsIdWindowsTlsSettings -DotNetFwUseSystemDefault -DotNetFwUseStrongCrypto -IEDisableLegacySecurityProtocols
```

Sets recommended TLS settings for .NET Framework applications and Internet Explorer (Internet Options) which should default to TLS 1.2+ on Windows 8/2012 and later.

### Example 2

```powershell
Set-MsIdWindowsTlsSettings -DisableClientLegacyTlsVersions
```

Disables TLS 1.1 and earlier for the entire operating system.

## Parameters

### -DotNetFwUseSystemDefault

    System-wide .NET Framework setting to allow the operating system to choose the protocol.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -DotNetFwUseStrongCrypto

    System-wide .NET Framework setting to use more secure network protocols (TLS 1.2, TLS 1.1, and TLS 1.0) and blocks protocols that are not secure.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -IEDisableLegacySecurityProtocols

    Internet Explorer (Internet Options) setting to disable use of TLS 1.1 and earlier.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```

### -DisableClientLegacyTlsVersions

    System-wide Windows Secure Channel setting to disable all use of TLS 1.1 and earlier.

```yaml
Type: SwitchParameter
Required: false
Default value: False
Accept pipeline input: false
Accept wildcard characters: false
```


