
# Deploying cubes between dev-test-prod
## 1.Synchronize Analysis Services Databases - method
For SQL Server Analysis Services, use the Synchronize Database Wizard to synchronize the metadata and data between any two databases.
The Synchronize Wizard can be used to copy both data and metadata from a source server to a destination server. If the destination server does not have a copy of the database that you want to deploy, a new database is copied to the destination server. If the destination server already has a copy of the same database, the database on the destination server is updated to use the metadata and data of the source database.
### Prerequisites
* SSAS version and compatibility level should be the same on all environments
* User on the destination (or target) servermust be a member of the Analysis Services server administrator role
* User on the source server must have Full Control permissions on the source database
* TCP port 2383 must be open on both servers
* The server deployment mode must be identical on each server (Multidimensional/Power Pivot for SharePoint/Tabular)
## 2.Deploy model solutions by using XMLA - method
Use SQL Server Management Studio to generate an XMLA script of the metadata of an existing SQL Server Analysis Services database, and then run that script on another server to recreate the initial database. XMLA scripts are easily formed in SQL Server Management Studio by defining the deployment process, then codifying it and saving it in an XMLA script. Once you have the XMLA script in a saved file, you can easily run the script according to a schedule, or embed the script in an application that connects directly to an instance.

You can use the generated XMLA script from an SQL Server Analysis Services database in many ways, including:
* To maintain a backup script that allows you to recreate all the database objects and permissions.
* To create or update database development code.
* To create a test or development environment from an existing schema.

