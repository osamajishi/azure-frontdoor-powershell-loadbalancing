# Load Balancing Two Web Apps with Azure Front Door and PowerShell

## Objective

Create two regional web apps, configure Azure Front Door with an origin group and routing rule through Azure PowerShell, and validate failover to the secondary origin.

## Resources Created

- Azure Front Door profile `contosoAFD`, Standard tier
- Front Door endpoint `contosofrontend`
- Origin group `og` with origins `contoso1` and `contoso2`
- Route `defaultroute` linking the endpoint to the origin group
- Web app `Webapp-demo13o` in Central US on `myAppServicePlanCentralUS`
- Web app `Webapp-demo23o` in East US 2 on `myAppServicePlanEastUS2`

## Implementation

### 1. Create the backend web apps

Created `Webapp-demo13o` in Central US and `Webapp-demo23o` in East US 2 with `New-AzWebApp`.

![Create two web apps](images/01-create-two-web-apps.png)

### 2. Create the Front Door profile and endpoint

Created the Standard Front Door profile `contosoAFD` and endpoint `contosofrontend` with `New-AzFrontDoorCdnProfile` and `New-AzFrontDoorCdnEndpoint`.

![Create Front Door profile](images/02-create-front-door-profile.png)

![Create Front Door endpoint](images/03-create-front-door-endpoint.png)

### 3. Configure the origin group

Created origin group `og` with health probe and load balancing settings, then added both web apps as origins.

![Create origin group](images/04-create-origin-group.png)

![Add origins](images/05-add-origins.png)

### 4. Configure the routing rule

Created route `defaultroute` linking `contosofrontend` to origin group `og` with HTTPS redirection enabled.

![Create route](images/06-create-route.png)

### 5. Review the deployed resources

Reviewed the resource group to confirm the Front Door profile, App Service plans, and web apps.

![Resource group resources](images/07-resource-group-resources.png)

## Validation

Retrieved the Front Door endpoint hostname and opened it in a browser, confirming routing to a backend web app. Stopping the primary web app `Webapp-demo13o` with `Stop-AzWebApp` rerouted traffic to the secondary origin.

![Get Front Door hostname](images/08-get-front-door-hostname.png)

![Verify front end](images/09-verify-front-end.png)

![Stop primary web app](images/10-stop-primary-web-app.png)

![Verify failover rerouting](images/11-verify-failover-rerouting.png)

## Key Learnings

- Creating regional web app backends with Azure PowerShell
- Configuring Front Door profiles, endpoints, origin groups, and routes
- Health probes and load balancing settings for origins
- Validating automatic failover between origins
