The hierarchy of Fabric components is as follows:

* Tenant
* Fabric Capacity
* Fabric Workspace
* Fabric Items

![](https://learn.microsoft.com/en-us/fabric/enterprise/media/licenses/tenants-capacities.png#lightbox)

# Tenant
## Microsoft 365 tenant
A Microsoft 365 tenant is a dedicated instance of the services of Microsoft 365 and your organization data stored within a specific default location, such as Europe or North America. You create a Microsoft 365 tenant when you purchase one or more products from Microsoft, such as Microsoft 365 E3 or E5, and a set of licenses for each.

Your Microsoft 365 tenant also includes a Microsoft Entra tenant, which is a dedicated instance of Microsoft Entra ID for user accounts, groups, and other objects. Each Microsoft Entra tenant is distinct, unique, and separate from all other Microsoft Entra tenants. While your organization can have multiple Microsoft Entra tenants that you can set up with Azure subscriptions, **Microsoft 365 tenants can only use a single Microsoft Entra tenant, the one that was created when you created the tenant.**

[MS Learn Tenant management](https://learn.microsoft.com/en-us/microsoft-365/solutions/tenant-management-overview?view=o365-worldwide)

A Microsoft tenant is closely tied to a domain name, acting as a centralized hub for your assets, including subscriptions, licenses, users, and domains. It represents a logical mapping of your organization’s structure. While SaaS offerings like the Power platform, Dynamics 365, and Microsoft 365 are regionally housed within tenants, PaaS and IaaS services like Azure offer more flexibility, allowing deployment in any Azure data center worldwide.