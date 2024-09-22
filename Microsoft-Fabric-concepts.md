The hierarchy of Fabric components is as follows:

* Tenant
* Fabric Capacity
* Fabric Workspace
* Fabric Items

![](https://learn.microsoft.com/en-us/fabric/enterprise/media/licenses/tenants-capacities.png#lightbox)

# Tenant

Microsoft Fabric is deployed to a [Microsoft Entra tenant](https://learn.microsoft.com/en-us/microsoft-365/education/deploy/intro-azure-active-directory#what-is-an-azure-ad-tenant). Each tenant is tied to a specific Domain Name System (DNS) and other domains can be added to the tenant. If you don't already have a Microsoft Entra tenant, you can either add your domain to an existing tenant or a tenant is created for you when you acquire a free, trial, or paid license for a Microsoft online service. Once you have your tenant, you can add capacities to it.

### Microsoft 365 tenant
_A Microsoft 365 tenant is a dedicated instance of the services of Microsoft 365 and your organization data stored within a specific default location, such as Europe or North America. You create a Microsoft 365 tenant when you purchase one or more products from Microsoft, such as Microsoft 365 E3 or E5, and a set of licenses for each._

_Your Microsoft 365 tenant also includes a Microsoft Entra tenant, which is a dedicated instance of Microsoft Entra ID for user accounts, groups, and other objects. Each Microsoft Entra tenant is distinct, unique, and separate from all other Microsoft Entra tenants. While your organization can have multiple Microsoft Entra tenants that you can set up with Azure subscriptions, **Microsoft 365 tenants can only use a single Microsoft Entra tenant, the one that was created when you created the tenant.**_

_[MS Learn Tenant management](https://learn.microsoft.com/en-us/microsoft-365/solutions/tenant-management-overview?view=o365-worldwide)_

_A Microsoft tenant is closely tied to a domain name, acting as a centralized hub for your assets, including subscriptions, licenses, users, and domains. It represents a logical mapping of your organization’s structure. While SaaS offerings like the Power platform, Dynamics 365, and Microsoft 365 are regionally housed within tenants, PaaS and IaaS services like Azure offer more flexibility, allowing deployment in any Azure data center worldwide._

# Capacity
A Microsoft Fabric capacity resides on a tenant. Each capacity that sits under a specific tenant is a distinct pool of resources allocated to Microsoft Fabric. The size of the capacity determines the amount of computation power available.

Your capacity allows you to:

* Use all the Microsoft Fabric features licensed by capacity
* Create Microsoft Fabric items and connect to other Microsoft Fabric items
* Save your items to a workspace and share them with a user that has an appropriate license

# Workspace
[Workspaces](https://learn.microsoft.com/en-us/fabric/get-started/workspaces) reside within capacities and are used as containers for Microsoft Fabric items. Each Microsoft Fabric user has a personal workspace known as My Workspace. More workspaces can be created to enable collaboration.

**Each Microsoft Entra tenant that has Fabric deployed to it, has a shared capacity that hosts all the My Workspaces and the workspaces with Pro or Premium Per User license mode. By default, workspaces are created in your tenant's shared capacity.** When your tenant has other capacities, workspaces - including My Workspaces - can be assigned to any capacity in your tenant.