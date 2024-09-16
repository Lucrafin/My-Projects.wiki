
# Deploying cubes between dev-test-prod
## Synchronize Analysis Services Databases method
### Prerequisites
* SSAS version and compatibility level should be the same on all environments
* User on the destination (or target) servermust be a member of the Analysis Services server administrator role
* User on the source server must have Full Control permissions on the source database
* TCP port 2383 must be open on both servers
* The server deployment mode must be identical on each server (Multidimensional/Power Pivot for SharePoint/Tabular)
## Deploy model solutions by using XMLA

