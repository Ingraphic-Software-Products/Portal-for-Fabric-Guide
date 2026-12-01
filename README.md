# Fabric Portal – Preparation Deployment Guide
For a more comprehensive guide that contains pictures please refer to the "Portal for Fabric - Preparation Deployment Guide" PDF file in this repository.

> **Owner**: Ingraphic AS  
> **Last updated**: December 1, 2026

## Table of Contents
- [Introduction](#introduction)
- [Roles Required](#roles-required)
- [Preparation Checklist](#preparation-checklist)
- [Deployment Steps](#deployment-steps)
  - [Register Resource Providers](#register-resource-providers)
  - [Azure Subscription](#azure-subscription)
  - [Microsoft Entra Configuration](#microsoft-entra-configuration)
  - [Entra Groups Configuration](#entra-groups-configuration)
  - [SQL Configuration](#sql-configuration)
  - [Service Principals](#service-principals)
  - [Fabric Configuration](#fabric-configuration)
  - [Tags](#tags)
- [Post Deployment Steps](#post-deployment-steps)
- [Troubleshooting](#troubleshooting)
- [Custom Domain (Optional)](#custom-domain-optional)

## Introduction

This guide is for technical resources responsible for creating the resources needed to deploy the "Portal for Microsoft Fabric" in Microsoft Azure.

The "Portal for Microsoft Fabric" will create the following resources during deployment:

| Resource | Description |
|----------|-------------|
| Log Analytics Workspace | Collect, analyze and query logs from various Azure services and applications |
| Application Insights | Monitoring service that provides real-time performance metrics and analytics |
| Automation Account | Enables process automation through runbooks for managing Fabric Capacity schedules |
| Runbooks | Workflow scripts in PowerShell that automate Fabric Capacity start up and pause times |
| Storage Account | Storage for data objects including blobs, files and tables, used for company logos, report images and application configuration settings |
| SQL Server and Database | Relational database that stores user, group, report data and references |
| Logic App | Low code workflow automation for sending invite emails to external users or customers |
| Key Vault | Secure storage for keys, secrets and credentials used by Container Applications |
| Container Apps Environment | Managed hosting environment for containerized applications |
| Container Instance | Serverless container service that runs isolated containers on-demand. Initializes the database, Fabric Capacity workspace, uploads necessary images and initializes the application |
| Container Apps | Managed serverless platform - main components of the frontend and backend |

## Roles Required

| Role | Description |
|------|-------------|
| Entra Administrator | Create Entra groups and assign users |
| Entra Application Developer | Create Service Principals and add permissions |
| Fabric Administrator | Configure Fabric and add the necessary configurations and settings to the Fabric portal (see [Fabric Configuration](#fabric-configuration)) |
| Owner role for Subscription | **IMPORTANT**: Due to how Azure Marketplace is set up, only a user with the Owner role at the Subscription level can successfully deploy the application from Azure Marketplace. Take this into account before deploying |

## Preparation Checklist

High-level checklist of required steps:

1. **Resource Providers** - Registering Resource Providers is essential for the deployment to be successful. This can be found in your Subscription
2. **Entra Primary Domain** - Used by the Portal Application. This can be found in Microsoft Entra ID
3. **Entra Groups** - Essential for access control and management. The following groups must be created – Users, Admins, Fabric Admins – in order to run the application
4. **Entra Application Registrations** - Also known as Service Principals; essential for the application to run, handling permissions, authentication, authorization and access to various resources. 3 Service Principals are needed – WEB, SPA and Fabric
5. **Fabric Capacity** - Used to access, manage and embed Fabric resources like workspaces, reports and dashboards

## Deployment Steps

### Register Resource Providers

The following resource providers must be registered before attempting to deploy the application, as not doing so will fail the deployment.

To find the Resource providers blade, go to Azure Portal → Subscriptions → Select Subscription → Settings → Resource providers.

Filter the providers by name and register the following:

- Microsoft.Advisor
- Microsoft.AlertsManagement
- Microsoft.App
- Microsoft.Automation
- Microsoft.ContainerInstance
- Microsoft.Fabric
- Microsoft.GuestConfiguration
- Microsoft.KeyVault
- Microsoft.Logic
- Microsoft.ManagedIdentity
- Microsoft.OperationalInsights
- Microsoft.PolicyInsights
- Microsoft.Security
- Microsoft.Solutions
- Microsoft.Sql
- Microsoft.Storage
- Microsoft.Web
- Microsoft.insights

Select the resource provider, then click the "Register" button.

### Azure Subscription

Ensure you have a valid Microsoft Azure subscription for the Portal for Fabric Deployment. The Managed Application and resources will be deployed to this subscription.

#### Resource Group
During the deployment a Resource group is needed to contain the Managed Application resource, which is then automatically used to build all the Azure resources needed to run the application. The resource group can be created before or during the deployment. This resource group will only contain the Managed Application resource. All other resources needed to run the application will be deployed to a separate Managed Resource Group.

**Recommended name**: rg-manapp-storage

> **IMPORTANT**: The customer name must be less than 20 characters, or services will fail.

### Microsoft Entra Configuration

#### Primary Domain Name
The primary domain name is needed during the deployment of the Portal for Microsoft Fabric.
- Go to Azure Portal → Microsoft Entra ID. You will find the Primary Domain field there

### Entra Groups Configuration

Create new groups that will be used by the application. **Register the Admin group first.**

| Group Name | Description | Suggested Name |
|------------|-------------|----------------|
| Portal Admin Group | Allows access to the Portal as admin. Users added to this group have access to the platform, as well as privileged permissions in the Portal application. Admins may invite new users, create groups, add reports, and remove, edit and customize existing configuration and components | SG_APP_{Company Standard}_Portal_Admins |
| Portal User Group | Allows access to the Portal as a user. Users added to this group can interact with and navigate through the application, but have limited permissions and may not add, edit or remove any existing components. After registering the Users group, be sure to add the Admins group as a member, along with other members | SG_APP_{Company Standard}_Portal_Users |
| Fabric Workspace Admin Group | Access to all workspaces created in the Portal application. This group sets the Admins and Owners of the newly created Fabric Workspaces | SG_APP_{Company Standard}_Portal_FabricAdmins |
| Portal Group Owner Admins | Allows access to the Portal as a group owner. Users added to this group can manage only the groups they have been assigned as owner of by an Admin | SG_APP_{Company Standard}_Portal_GroupOwner |
| Report Editors | Access to all reports deployed in Microsoft Fabric as Contributor role | SG_APP_{Company Standard}_Portal_ReportEditors |

Steps:
1. Go to Azure Portal → Microsoft Entra ID → Groups → Add New Group
2. Create the required groups as mentioned in the table above
3. Assign users to the groups
4. Do this for all groups

### SQL Configuration

#### SQL Server Administrator
SQL Server Administrator details are used for basic authentication to the database. These fields allow Administrators to log in to the SQL Server and database using only Username and Password. The SQL Server has strict password requirements, so make the password hard and unique.

**Username requirements**:
- May only contain lowercase and uppercase letters and numbers
- Must NOT start with numbers or symbols

**Password requirements**:
- At least 8 characters, maximum 128 characters
- Must contain uppercase and lowercase letters, numbers and symbols
- Not allowed symbols: `\` `"` `;` `'` `~`
- Example format: `P@ssw0rd1234!` (do NOT use this one). A strong password can be generated with a password generator, for example the [Norton Password Generator](https://my.norton.com/extspa/passwordmanager?path=pwd-gen)

#### SQL Server Entra Administrator (optional)
These fields are optional, but allow you to configure the SQL Server to accept Administrator logins using Entra Authentication, which is a more robust and secure solution than basic authentication.

**Add Entra user as SQL Server Administrator (optional)**: provide the UPN (User principal name) and Object ID of the Entra user you want to be Administrator for this SQL Server. These values can be found in Microsoft Entra ID → Users → (select user).

#### Office IP Address (Optional)
Needed for configuration of the SQL Server for manual access to the database. Azure resources have access by default, but to manually access the SQL Database as Administrator, the Office IP address needs to be provided. This step is optional, can be skipped and configured later, and does not affect the application.

Steps:
1. Find your public IP address, for example at a "what is my IP address" website
2. Copy the IPv4 field

### Service Principals

Service principals (Entra Application Registrations) manage authentication and authorization to the application and different resources, and secure access to them. They are essential to the Portal application and must be configured correctly.

#### 1. Web Service Principal
Create Entra Application for back-end. It serves as an identity for the application's backend service when it needs to interact with Azure resources and services, allowing the backend API to authenticate and authorize with Azure Entra for non-interactive, secure access.

Steps:
1. Go to Azure Portal → Microsoft Entra ID → App Registrations → "New Registration"
2. Name: `SP_Portal_WEB` (suggested, or choose your own)
3. Leave the rest of the configuration as is and click "Register"
4. Go to "Certificates & Secrets", create a new secret and set the expiration to 730 days. Copy the **Value** of the secret and save it for later use
5. In the "API Permissions" blade, click "Add a permission" → Microsoft Graph → Application permissions, and add:
   - Application.ReadWrite.All
   - Group.Create
   - Group.ReadWrite.All
   - User.Invite.All
   - User.Read (Delegated)
   - User.ReadWrite.All
6. Click "Grant admin consent for <tenant name>" and make sure the permissions are enabled for SP_Portal_WEB
7. In the "Expose an API" blade, click "Add a scope" (an automatically generated URI appears; click "Save and continue"), then configure:
   - Scope name: `access_as_user`
   - Who can consent?: Admins and users
   - Admin consent display name: Access Portal for Fabric
   - Admin consent description: Allows admins to access the Portal for Fabric
   - User consent display name: Access Portal for Fabric
   - User consent description: Allows users to access the Portal for Fabric

Later, once the SPA Service Principal is created, add it as an Authorized Client Application to create trust between the service principals.

Copy the Application (client) ID (found in the Overview blade) and the secret value to the required fields in the deployment window. The Enterprise Object ID is retrieved later in this guide.

#### 2. SPA Service Principal
Create Entra Application for front-end. This service principal enables users to sign in to the Portal using the Microsoft identity platform. It is a secure way to acquire tokens that are then used to call protected APIs (the backend service of the application).

Steps:
1. Go to Azure Portal → Microsoft Entra ID → App Registrations → "New Registration"
2. Name: `SP_Portal_SPA` (suggested)
3. Leave the rest of the configuration as is and click "Register"
4. In the "API Permissions" blade, add Microsoft Graph → Delegated permissions: email, offline_access, openid, profile, User.Read
5. In the same blade, click "Add a permission" → "APIs my organization uses", then select SP_Portal_WEB → access_as_user
6. Grant admin consent

Copy the Application (client) ID (found in the Overview blade) to the required field in the deployment.

Use the same Client ID in SP_Portal_WEB → Expose an API → "Add a client application". Paste the Client ID, select the Authorized scope, then click "Add application".

#### 3. Fabric Service Principal
Create Entra Application for Fabric API Access. Very similar to SP_Portal_WEB.

Steps:
1. Go to Azure Portal → Microsoft Entra ID → App Registrations → "New Registration"
2. Name: `SP_Portal_Fabric` (suggested)
3. Leave the rest of the configuration as is and click "Register"
4. As with SP_Portal_WEB, go to "Certificates & Secrets", create a new secret with 730 days expiration and copy the value
5. In the "API Permissions" blade, add the following PowerBI Delegated permissions and grant admin consent:
   - Capacity.ReadWrite.All
   - Dashboard.ReadWrite.All
   - Dataset.ReadWrite.All
   - PaginatedReport.ReadWrite.All
   - Report.ReadWrite.All
   - Workspace.ReadWrite.All
6. Add this Service Principal to the SG_APP_Portal_FabricAdmins group in Microsoft Entra → Groups

Copy the Client ID and secret value to the required fields in the deployment page. The Object IDs for SP_Portal_Fabric and SP_Portal_WEB are retrieved in the next step.

#### 4. Retrieve Enterprise Application Object IDs
Get the Enterprise application Object IDs for SP_Portal_WEB and SP_Portal_Fabric:
1. Go to Microsoft Entra ID → Enterprise applications
2. Search for SP_Portal_WEB and copy the Object ID. Do the same for SP_Portal_Fabric
3. Paste these values into their corresponding fields in the deployment page

### Fabric Configuration

The following input is needed to connect the portal to the Microsoft Fabric Capacity used during the deployment.

If you already have an existing Fabric Capacity, you may use that. If not, a new Capacity must be created, and a Trial version can be used.

> **NOTE**: If you don't have an existing Fabric Capacity License and are having trouble setting up a regular or trial version, contact portalsupport@ingraphic.no.

Several settings must be enabled in Fabric for the solution to work:

1. In Fabric, select the gear icon at the top of the page → Admin portal
2. In "Tenant settings", enable the following:

| Section | Setting to be enabled |
|---------|-----------------------|
| Microsoft Fabric | Users can create Fabric items |
| Workspace settings | Create workspaces |
| Developer settings | Service principals can create workspaces, connections, and deployment pipelines |
| Developer settings | Service principals can call public Fabric APIs |

If a Security group is required for these settings, add SP_Portal_Fabric to that group.

#### Existing Fabric Capacity (optional)
- Check the "Do you have an existing Fabric Capacity which you would like to use?" checkbox in the deployment if you already have one, and fill in the name of the Fabric Capacity resource in the text field below it
- The resource name is required if the checkbox is checked: the initialization container needs it to retrieve the Capacity License ID
- Leave the name blank if you would like the deployment to create a Fabric Capacity for you

> **IMPORTANT**: If you use your own Fabric Capacity, add the SP_Portal_Fabric service principal as Capacity Administrator to your existing Fabric Capacity and save.

### Tags
Tags are essential for good organization and resource management in Azure. Good tagging practices allow for easier and better insights and cost management, and help you categorize resources by department, project or environment.

## Post Deployment Steps

### Logic App for Email Invitations
The Logic app is required to send invitation e-mails to new and existing customers. It uses the Outlook messaging system to send e-mails, so it must be authenticated. Once the deployment is done:
1. Go to the API connection resource called "office 365"
2. Navigate to General → Edit API connection → Authorize
3. Authenticate with the email address you want emails to be sent from
4. Save the connection

## Troubleshooting

If the deployment has succeeded, you can access the application to confirm that it works: go to the newly created Resource group, select the frontend container app named `ca-<customername>-cp-front` and click on the URL. If the deployment and initialization were successful, you will be prompted to sign in and can then use the application. If you cannot access the application or it doesn't load, see below.

### Deployment Fails
- Check the error messages presented under the deployment
- Verify you have Owner permissions at the Subscription level
- Azure will show an error message for any other problems. If you need assistance, contact us

### Successful Deployment but Application Does Not Work
1. Check the Container Instance named "initialization-container"
2. Go to Settings → Containers → Logs 
3. Review error messages
4. The most probable issues are:
   - Permissions not correctly set
   - Fabric not configured correctly

   Check the permissions and configurations as explained above.

If you have any problems and/or need assistance, contact: portalsupport@ingraphic.no

## Custom Domain (Optional)

Azure resources are deployed with mostly random URLs, which may not suit your organization's standards. To use your own domain, configure the portal as described below.

1. Go to the frontend container app `capp-{name}-se-frontend` → Networking → Custom Domains → "Add custom domain"
2. Upload your certificate and complete the other required configuration
3. Reconfigure the frontend and backend apps and update the Service Principal redirect URIs (see below)

### Frontend Container App
1. Go to `capp-{name}-se-frontend` → Application → Containers → Environment Variables
2. Change `REDIRECT_URI` and `POST_LOGOUT_REDIRECT_URI` to **Manual entry** and replace the old domain with the new one:
   - `REDIRECT_URI` - `{your-new-domain}/home`
   - `POST_LOGOUT_REDIRECT_URI` - `{your-new-domain}/login`
3. Click Save. This creates a new revision (redeploys the app with the new variables)

### Backend Container App
1. Go to `capp-{name}-se-backend` → Application → Containers → Environment Variables
2. Update `FRONTEND_URL` to `{your-new-domain}`
3. Change the Invitation redirect URI to `{your-new-domain}`
4. Add the new domain to the CORS list on the backend container
5. Click Save. This creates a new revision

### Service Principal
1. Go to Microsoft Entra ID → App registrations → SP_Portal_SPA → Manage → Authentication
2. In the Single-page application Redirect URIs section, click "Add URI" and add:
   - `{your-new-domain}`
   - `{your-new-domain}/login`
   - `{your-new-domain}/home`

The application is now fully functional on the new domain. For problems, contact Ingraphic at apps@ingraphic.no or support@ingraphic.no.
