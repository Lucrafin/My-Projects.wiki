The on-premises data gateway acts as a bridge to provide quick and secure data transfer between on-premises data (data that isn't in the cloud) and several Microsoft cloud services. These cloud services include Power BI, PowerApps, Power Automate, Azure Analysis Services, and Azure Logic Apps. By using a gateway, organizations can keep databases and other data sources on their on-premises networks, yet securely use that on-premises data in cloud services.

Gateway is an application that can be installed on any server in the local domain. The gateway is responsible for creating the connection and passing data through.

![Gateway architecture](https://datascientest.com/wp-content/uploads/2022/09/data-gateway-fonctionnement.png)

## The flow of execution for the Power BI gateway
1. Gateway installed on a machine in the on-premises domain. During this installation, credentials are stored in local and Power BI services.
1. Credentials entered for the data source in Power BI are encrypted and then stored in the cloud. Only the gateway can decrypt the credentials.
1. Power BI service kicks off a dataset refresh; this happens through a Scheduler service in Power BI.
1. Data Movement Service analyses the query and pushes it to the appropriate service bus instance.
1. There is a queue of requests on the service bus. Gateway pulls the bus for pending requests.
1. Gateway gets the query and executes it on the data source.
1. After getting the result, the gateway pushes that back to Power BI.

![Gateway execution flow](https://i0.wp.com/radacad.com/wp-content/uploads/2017/12/2017-12-13_14h28_29.png?w=733&ssl=1)

## Requirements

Minimum:

* .NET Framework 4.7.2 (Gateway release December 2020 and earlier)
* .NET Framework 4.8 (Gateway release February 2021 and later)
* A 64-bit version of Windows 8 or a 64-bit version of Windows Server 2012 R2 with [current TLS 1.2 and cipher suites](https://learn.microsoft.com/en-us/power-platform/admin/onpremises-server-cipher-tls-requirements)
* 4-GB disk space for [performance monitoring](https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-performance#gateway-performance-monitoring-public-preview) logs (in the default configuration)

Recommended:

* An 8-core CPU
* 8 GB of memory
* A 64-bit version of Windows Server 2012 R2 or later
* Solid-state drive (SSD) storage for spooling.

Ports that need to be open for the gateway are all outbound ports: TCP 443 (default), 5671, 5672, 9350, thru 9354. The gateway does not require inbound ports.


## Outbound Azure Connections

The gateway relies on Azure Relay for cloud connectivity. The gateway correspondingly establishes outbound connections to its associated Azure region.

If you registered for either a Power BI tenant or an Office 365 tenant, your Azure region defaults to the region of that service. Otherwise, your Azure region might be the one closest to you.

If a firewall blocks outbound connections, configure the firewall to allow outbound connections from the gateway to its associated Azure region. The firewall rules on the gateway server and/or customer's proxy servers need to be updated to allow outbound traffic from the gateway server to the below endpoints. If your firewall does not support wildcards, then use the IP addresses from [Azure IP Ranges and Service Tags](https://www.microsoft.com/en-us/download/details.aspx?id=56519). Note that they will need to be kept in sync each month.

We recommend that you allow the "*.servicebus.windows.net" Domain Name System (DNS). For guidance on how to set up your on-premises firewall and/or proxy using fully qualified domain names (FQDNs) instead of using IP addresses that are subject to change, follow the steps in [Azure WCF Relay DNS Support](https://techcommunity.microsoft.com/t5/messaging-on-azure/azure-wcf-relay-dns-support/ba-p/370775).

Alternatively, you allow the IP addresses for your data region in your firewall. Use the JSON files listed below, which are updated weekly.



## Types of gateways

There are three different types of gateways, each for a different scenario:

* On-premises data gateway: Allows multiple users to connect to multiple on-premises data sources. With a single gateway installation, you can use an on-premises data gateway with all supported services. This gateway is well suited to complex scenarios in which multiple people access multiple data sources.

* On-premises data gateway (personal mode): Allows one user to connect to sources and can’t be shared with others. An on-premises data gateway (personal mode) can only be used with Power BI. This gateway is well suited to scenarios in which you’re the only person who creates reports, and you don't need to share any data sources with others.

* Virtual network data gateway: Allows multiple users to connect to multiple data sources secured using virtual networks. No installation is required because it's a Microsoft managed service. This gateway is well suited to complex scenarios in which multiple people access multiple data sources.

### On-premises data gateway (standard mode)

An [on-premises data gateway (standard mode)](https://learn.microsoft.com/en-us/power-bi/connect-data/service-gateway-onprem-indepth) allows multiple users to connect to data sources that through a single shared gateway. Typically, you centrally install and manage standard mode gateways on an always-on VM. With a standard mode gateway, you can connect to data from multiple services, such as Fabric, Power BI, and other Power Platform services.

![Data gateway standard mode](https://learn.microsoft.com/en-us/power-bi/guidance/media/powerbi-implementation-planning-data-gateways/standard-mode-gateway.svg)

Public Cloud Domain names	Outbound ports	Description
*.download.microsoft.com	80	Used to download the installer. The gateway app also uses this domain to check the version and gateway region.
*.powerbi.com	443	Used to identify the relevant Power BI cluster.
*.analysis.windows.net	443	Used to identify the relevant Power BI cluster.
*.login.windows.net, login.live.com, aadcdn.msauth.net, login.microsoftonline.com, *.microsoftonline-p.com	443	Used to authenticate the gateway app for Microsoft Entra ID and OAuth2. Note that additional URLs could be required as part of the Microsoft Entra ID sign in process that can be unique to a tenant.
*.servicebus.windows.net	5671-5672	Used for Advanced Message Queuing Protocol (AMQP).
*.servicebus.windows.net	443 and 9350-9354	Listens on Azure Relay over TCP. Port 443 is required to get Azure Access Control tokens.
*.msftncsi.com	80	Used to test internet connectivity if the Power BI service can't reach the gateway.
*.dc.services.visualstudio.com	443	Used by AppInsights to collect telemetry.
*.frontend.clouddatahub.net	443	Required for Fabric Pipeline execution.
*.datawarehouse.pbidedicated.windows.net	1433	Old endpoint used by Dataflow Gen2 to connect to the staging lakehouse. [Learn more](https://learn.microsoft.com/en-us/fabric/data-factory/gateway-considerations-output-destinations#solution-set-new-firewall-rules-on-server-running-the-gateway)
*.datawarehouse.fabric.microsoft.com	1433	New endpoint used by Dataflow Gen2 to connect to the staging lakehouse. [Learn more](https://learn.microsoft.com/en-us/fabric/data-factory/gateway-considerations-output-destinations#solution-set-new-firewall-rules-on-server-running-the-gateway)Public Cloud Domain names	Outbound ports	Description
*.download.microsoft.com	80	Used to download the installer. The gateway app also uses this domain to check the version and gateway region.
*.powerbi.com	443	Used to identify the relevant Power BI cluster.
*.analysis.windows.net	443	Used to identify the relevant Power BI cluster.
*.login.windows.net, login.live.com, aadcdn.msauth.net, login.microsoftonline.com, *.microsoftonline-p.com	443	Used to authenticate the gateway app for Microsoft Entra ID and OAuth2. Note that additional URLs could be required as part of the Microsoft Entra ID sign in process that can be unique to a tenant.
*.servicebus.windows.net	5671-5672	Used for Advanced Message Queuing Protocol (AMQP).
*.servicebus.windows.net	443 and 9350-9354	Listens on Azure Relay over TCP. Port 443 is required to get Azure Access Control tokens.
*.msftncsi.com	80	Used to test internet connectivity if the Power BI service can't reach the gateway.
*.dc.services.visualstudio.com	443	Used by AppInsights to collect telemetry.
*.frontend.clouddatahub.net	443	Required for Fabric Pipeline execution.
*.datawarehouse.pbidedicated.windows.net	1433	Old endpoint used by Dataflow Gen2 to connect to the staging lakehouse. [Learn more](https://learn.microsoft.com/en-us/fabric/data-factory/gateway-considerations-output-destinations#solution-set-new-firewall-rules-on-server-running-the-gateway)
*.datawarehouse.fabric.microsoft.com	1433	New endpoint used by Dataflow Gen2 to connect to the staging lakehouse. [Learn more](https://learn.microsoft.com/en-us/fabric/data-factory/gateway-considerations-output-destinations#solution-set-new-firewall-rules-on-server-running-the-gateway)