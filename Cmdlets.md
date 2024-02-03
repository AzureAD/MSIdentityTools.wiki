# Cmdlets contained in the MSIdentityTools Module

| Command | Synopsys |
| --- | --- |
| [Add-MsIdServicePrincipal](./Add-MsIdServicePrincipal) | Create service principal for existing application registration |
| [Confirm-MsIdJwtTokenSignature](./Confirm-MsIdJwtTokenSignature) | Validate the digital signature for JSON Web Token. |
| [ConvertFrom-MsIdAadcAadConnectorSpaceDn](./ConvertFrom-MsIdAadcAadConnectorSpaceDn) | Convert Azure AD connector space object Distinguished Name (DN) in AAD Connect |
| [ConvertFrom-MsIdAadcSourceAnchor](./ConvertFrom-MsIdAadcSourceAnchor) | Convert Azure AD Connect metaverse object sourceAnchor or Azure AD ImmutableId to sourceGuid. |
| [ConvertFrom-MsIdJwtToken](./ConvertFrom-MsIdJwtToken) | Convert Msft Identity token structure to PowerShell object. |
| [ConvertFrom-MsIdSamlMessage](./ConvertFrom-MsIdSamlMessage) | Convert SAML Message structure to PowerShell object. |
| [ConvertFrom-MsIdUniqueTokenIdentifier](./ConvertFrom-MsIdUniqueTokenIdentifier) | Convert Azure AD Unique Token Identifier to Request Id. |
| [Expand-MsIdJwtTokenPayload](./Expand-MsIdJwtTokenPayload) | Extract Json Web Token (JWT) payload from JWS structure to PowerShell object. |
| [Export-MsIdAppConsentGrantReport](./Export-MsIdAppConsentGrantReport) | Lists and categorizes privilege for delegated permissions (OAuth2PermissionGrants) and application permissions (AppRoleAssignments).
NOTE: This cmdlet can take many hours to run on large tenants. |
| [Find-MsIdUnprotectedUsersWithAdminRoles](./Find-MsIdUnprotectedUsersWithAdminRoles) | Find Users with Admin Roles that are not registered for MFA |
| [Get-MsIdAdfsSamlToken](./Get-MsIdAdfsSamlToken) | Initiates a SAML logon request to and AD FS server to generate log activity and returns the user token. |
| [Get-MsIdAdfsSampleApp](./Get-MsIdAdfsSampleApp) | Returns the list of availabe sample AD FS relyng party trust applications available in this module. These applications do NOT use real endpoints and are meant to be used as test applications. |
| [Get-MsIdAdfsWsFedToken](./Get-MsIdAdfsWsFedToken) | Initiates a Ws-Fed logon request to and AD FS server to generate log activity and returns the user token. |
| [Get-MsIdAdfsWsTrustToken](./Get-MsIdAdfsWsTrustToken) | Initiates a Ws-Trust logon request to and AD FS server to generate log activity and returns the user token. |
| [Get-MsIdApplicationIdByAppId](./Get-MsIdApplicationIdByAppId) | Lookup Application Registration by AppId |
| [Get-MsIdAuthorityUri](./Get-MsIdAuthorityUri) | Build Microsoft Identity Provider Authority URI |
| [Get-MsIdAzureIpRange](./Get-MsIdAzureIpRange) | Get list of IP ranges for Azure |
| [Get-MsIdCrossTenantAccessActivity](./Get-MsIdCrossTenantAccessActivity) | Gets cross tenant user sign-in activity |
| [Get-MsIdGroupWithExpiration](./Get-MsIdGroupWithExpiration) | Return groups with an expiration date via lifecycle policy. |
| [Get-MsIdGroupWritebackConfiguration](./Get-MsIdGroupWritebackConfiguration) | Gets the group writeback configuration for the group ID |
| [Get-MsIdHasMicrosoftAccount](./Get-MsIdHasMicrosoftAccount) | Returns true if the user's mail is a Microsoft Account |
| [Get-MsIdInactiveSignInUser](./Get-MsIdInactiveSignInUser) | Retrieve Users who have not had interactive sign ins since XX days ago |
| [Get-MsIdIsViralUser](./Get-MsIdIsViralUser) | Returns true if the user's mail domain is a viral (unmanaged) Azure AD tenant. |
| [Get-MsIdMsftIdentityAssociation](./Get-MsIdMsftIdentityAssociation) | Parse Microsoft Identity Association Configuration for a Public Domain (such as published apps) |
| [Get-MsIdO365Endpoints](./Get-MsIdO365Endpoints) | Get list of URLs and IP ranges for O365 |
| [Get-MsIdOpenIdProviderConfiguration](./Get-MsIdOpenIdProviderConfiguration) | Parse OpenId Provider Configuration and Keys |
| [Get-MsIdProvisioningLogStatistics](./Get-MsIdProvisioningLogStatistics) | Get Statistics for Set of Azure AD Provisioning Logs |
| [Get-MsIdSamlFederationMetadata](./Get-MsIdSamlFederationMetadata) | Parse Federation Metadata |
| [Get-MsIdServicePrincipalIdByAppId](./Get-MsIdServicePrincipalIdByAppId) | Lookup Service Principal by AppId |
| [Get-MsIdSigningKeyThumbprint](./Get-MsIdSigningKeyThumbprint) | Get signing keys used by Azure AD. |
| [Get-MsIdUnmanagedExternalUser](./Get-MsIdUnmanagedExternalUser) | Returns a list of all the external users in the tenant that are unmanaged (viral users). |
| [Get-MsIdUnredeemedInvitedUser](./Get-MsIdUnredeemedInvitedUser) | Retrieve Users who have not had interactive sign ins since XX days ago |
| [Import-MsIdAdfsSampleApp](./Import-MsIdAdfsSampleApp) | Imports a list availabe sample AD FS relyng party trust applications available in this module, the list is created by the Get-MsIdAdfsSampleApps cmdlet. These applications do NOT use real endpoints and are meant to be used as test applications. |
| [Import-MsIdAdfsSamplePolicy](./Import-MsIdAdfsSamplePolicy) | Imports the 'MsId Block Off Corp and VPN' sample AD FS access control policy. This policy is meant to be used as test policy. |
| [Invoke-MsIdAzureAdSamlRequest](./Invoke-MsIdAzureAdSamlRequest) | Invoke Saml Request on Azure AD. |
| [New-MsIdClientSecret](./New-MsIdClientSecret) | Generate Random Client Secret for application registration or service principal in Azure AD. |
| [New-MsIdSamlRequest](./New-MsIdSamlRequest) | Create New Saml Request. |
| [New-MsIdTemporaryUserPassword](./New-MsIdTemporaryUserPassword) | Generate Random password for user in Azure AD. |
| [New-MsIdWsTrustRequest](./New-MsIdWsTrustRequest) | Create a WS-Trust request. |
| [Reset-MsIdExternalUser](./Reset-MsIdExternalUser) | Resets the redemption state of an external user. |
| [Resolve-MsIdAzureIpAddress](./Resolve-MsIdAzureIpAddress) | Lookup Azure IP address for Azure Cloud, Region, and Service Tag. |
| [Resolve-MsIdTenant](./Resolve-MsIdTenant) | Resolve TenantId or DomainName to an Azure AD Tenant |
| [Revoke-MsIdServicePrincipalConsent](./Revoke-MsIdServicePrincipalConsent) | Revoke Existing Consent to an Azure AD Service Principal. |
| [Set-MsIdServicePrincipalVisibleInMyApps](./Set-MsIdServicePrincipalVisibleInMyApps) | Toggles whether application service principals are visible when launching myapplications.microsoft.com (MyApps) |
| [Set-MsIdWindowsTlsSettings](./Set-MsIdWindowsTlsSettings) | Set TLS settings on Windows OS to use more secure TLS protocols. |
| [Show-MsIdJwtToken](./Show-MsIdJwtToken) | Show Json Web Token (JWT) decoded in Web Browser using diagnostic web app. |
| [Show-MsIdSamlToken](./Show-MsIdSamlToken) | Show Saml Security Token decoded in Web Browser using diagnostic web app. |
| [Split-MsIdEntitlementManagementConnectedOrganization](./Split-MsIdEntitlementManagementConnectedOrganization) | Split elements of a connectedOrganization |
| [Test-MsIdAzureAdDeviceRegConnectivity](./Test-MsIdAzureAdDeviceRegConnectivity) | Test connectivity on Windows OS for Azure AD Device Registration |
| [Test-MsIdCBATrustStoreConfiguration](./Test-MsIdCBATrustStoreConfiguration) | Test & report for common mis-configuration issues with the Entra ID Certificate Trust Store |
| [Update-MsIdApplicationSigningKeyThumbprint](./Update-MsIdApplicationSigningKeyThumbprint) | Update a Service Princpal's preferredTokenSigningKeyThumbprint to the specified certificate thumbprint |
| [Update-MsIdGroupWritebackConfiguration](./Update-MsIdGroupWritebackConfiguration) | Update an Azure AD cloud group settings to writeback as an AD on-premises group |

