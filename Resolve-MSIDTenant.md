# SYNOPSIS
    Resolve TenantId or DomainName to an Azure AD Tenant

# DESCRIPTION
    Resolves TenantID or DomainName values to an Azure AD tenant to retrieve metadata about the tenant when resolved
# EXAMPLE
    Resolve-MSIDTenant -Tenant example.com
# EXAMPLE
    Resolve-MSIDTenant -TenantId c19543f3-d36c-435c-ad33-18f11b8c1a15
# EXAMPLE
    Resolve-MSIDTenant -Tenant "example.com","c19543f3-d36c-435c-ad33-18f11b8c1a15"
# EXAMPLE
    $DomainList = get-content .\DomainList.txt
    Resolve-MSIDTenant -Tenant $DomainList
# NOTES
    - Azure AD OIDC Metadata endpoint - https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-protocols-oidc#fetch-the-openid-connect-metadata-document
    - A Result of NotFound does not mean that the tenant does not exist at all, but it might be in a different cloud environment.   Additional queries to other environments may result in it being found.