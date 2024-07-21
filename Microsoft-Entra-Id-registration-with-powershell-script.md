# This is your file that can be invoked by other consumers example registerApi-clients.ps1 (link will also help: https://blog.icewolf.ch/archive/2022/12/02/create-azure-ad-app-registration-with-microsoft-graph-powershell)

param (
    [Parameter(Mandatory = $true)]
    [string] $ApiName,

    [Parameter(Mandatory = $true)]
    [string] $ApiIdentifierUri,

    [Parameter(Mandatory = $true)]
    [string[]] $ApiScopes,

    [Parameter(Mandatory = $true)]
    [array] $Clients  # Array of hash tables, each defining a client with 'Name', 'RedirectUris', 'Scopes', and 'Roles'
)

<#
1. Register API
    - API registration requires apiName, -ApiIdentifierUri, scopes (optional)
2. Register Clients
    - Client registration requires clientName, RedirectUris (optional), Scopes (optional), Roles (optional)

    For machine to machine calls. it needs roles to be define. For interactive ui, it needs redirecturi and scopes.
#>

<#
Call script like below
$clients = @(
    @{
        Name = "Client1"
        RedirectUris = "https://client1redirecturi"
        Scopes = @("scope1", "scope2")
        Roles = @("role1", "role2")
    },
    @{
        Name = "Client2"
        RedirectUris = @("https://client2redirecturi1", "https://client2redirecturi2")
        Scopes = @("scope3", "scope4")
        Roles = @("role3", "role4")
    }
)

.\registerApi-ClientsScript.ps1 -ApiName "MyAPI" -ApiIdentifierUri "api://myapi" -ApiScopes @("scope1", "scope2", "scope3", "scope4") -Clients $clients
#>

# Install Microsoft.Graph.Applications module if not already installed
# Install-Module -Name Microsoft.Graph.Applications

# Import the module
Import-Module -Name Microsoft.Graph.Applications



# Function to get an application by display name
function Get-ApplicationByDisplayName {
    param (
        [string] $DisplayName
    )
    $app = Get-MgApplication -Filter "displayName eq '$DisplayName'" #-ErrorAction SilentlyContinue
    return $app
}

# Function to update an application
function Update-Application {
    param (
        [string] $AppId,
        [object] $AppUpdateBody
    )

    Update-MgApplication -ApplicationId $AppId -Application $AppUpdateBody
}

if (!$api) {
    Write-Output "API not found. Creating new API..."

    $apiBody = @{
        displayName     = $ApiName
        identifierUris  = @($ApiIdentifierUri)
        oauth2Permissions = @(
            @{
                adminConsentDescription = "Allows the app to access $ApiName API"
                adminConsentDisplayName = "Access $ApiName API"
                id                      = (New-Guid).Guid
                type                    = "Admin"
                value                   = ($ApiScopes | 
                ForEach-Object{ 
                    @{ 
                        adminConsentDescription = "Allows the app to access $_ scope"; 
                        adminConsentDisplayName = "Access $_ scope"; 
                        id = (New-Guid).Guid; 
                        type = "Admin"; 
                        value = $_ 
                    } })
            }
        )
    }

    $api = New-MgApplication -Application $apiBody
}
else {
    Write-Output "API found. Updating API..."

    # Update API scopes if necessary
    $api.oauth2Permissions = @(
        @{
            adminConsentDescription = "Allows the app to access $ApiName API"
            adminConsentDisplayName = "Access $ApiName API"
            id                      = (New-Guid).Guid
            type                    = "Admin"
            value                   = ($ApiScopes | 
            ForEach-Object { 
                @{ 
                    adminConsentDescription = "Allows the app to access $_ scope"; 
                    adminConsentDisplayName = "Access $_ scope"; 
                    id = (New-Guid).Guid; 
                    type = "Admin"; 
                    value = $_ 
                } })
        }
    )

    Update-Application -AppId $api.id -AppUpdateBody $api
}

# Register or update each client
foreach ($clientInfo in $Clients) {
    $clientName = $clientInfo.Name
    $clientRedirectUris = $clientInfo.RedirectUris
    $clientScopes = $clientInfo.Scopes
    $clientRoles = $clientInfo.Roles

    $client = Get-ApplicationByDisplayName -DisplayName $clientName

    if (!$client) {
        Write-Output "Client '$clientName' not found. Creating new client..."

        $clientBody = @{
            displayName         = $clientName
            redirectUris        = @($clientRedirectUris)
            requiredResourceAccess = @(
                @{
                    resourceAppId = $api.id
                    resourceAccess = @()
                }
            )
        }

        # Add client scopes
        foreach ($scope in $clientScopes) {
            $clientBody.requiredResourceAccess[0].resourceAccess += @{
                id   = (New-Guid).Guid
                type = "Scope"
                scope = $scope
            }
        }

        # Add client roles
        foreach ($role in $clientRoles) {
            $clientBody.requiredResourceAccess[0].resourceAccess += @{
                id   = (New-Guid).Guid
                type = "Role"
                roleDefinitionId = $role
            }
        }

        $client = New-MgApplication -Application $clientBody
    }
    else {
        Write-Output "Client '$clientName' found. Updating client..."

        # Update client scopes if necessary
        $client.requiredResourceAccess = @(
            @{
                resourceAppId = $api.id
                resourceAccess = @()
            }
        )

        # Add client scopes
        foreach ($scope in $clientScopes) {
            $client.requiredResourceAccess[0].resourceAccess += @{
                id   = (New-Guid).Guid
                type = "Scope"
                scope = $scope
            }
        }

        # Add client roles
        foreach ($role in $clientRoles) {
            $client.requiredResourceAccess[0].resourceAccess += @{
                id   = (New-Guid).Guid
                type = "Role"
                roleDefinitionId = $role
            }
        }

        Update-Application -AppId $client.id -AppUpdateBody $client
    }
}

Write-Output "API and clients registration completed successfully."
