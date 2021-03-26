| Previous [Large Scale Deployment Using SQL FineBuild](Large-Scale-Deployment-Using-SQL-FineBuild) | [Development, Test and Production Environments](Development,-Test-and-Production-Environments) Next |
--- | ---

One of the strengths of SQL FineBuild is the ability to deploy standardised builds of SQL Server to a large number of machines.  This section describes how these deployments can be done and suggests an architecture that can be used.

When SQL Server is deployed on to a number of servers, the best practice is to identify a set of server roles and store these details in a [Site SQL Files Folder](Site-SQL-Files-Folder).  The organisation should also use separate [Development, Test and Production Environments](Development,-Test-and-Production-Environments).

The servers that form a given role should all be built in the same way.  Each organisation will have its own unique server roles, and the examples below show some roles that can be adapted as required.  Each role file would contain the FineBuild parameters that define the role, so that all servers in a given role can be built with the same configuration.

In addition to the role file, a separate install file will normally be created for each SQL instance that is to be installed, which would also be stored in the [Site SQL Files Folder](Site-SQL-Files-Folder).  As shown by the [Developer Workstation Role](Developer-Workstation-Role), it is useful to be pragmatic about when separate files for each SQL instance are used, compared to running the role file directly.

Details of the parameters used in the Role Files are given in [FineBuild Parameter Inventory](FineBuild-Parameter-Inventory).  Site-specific items can be configured automatically by SQL FineBuild, see [AutoConfig Processing](AutoConfig-Processing) for details.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Large Scale Deployment Using SQL FineBuild](Large-Scale-Deployment-Using-SQL-FineBuild) | [Top](SQL-Server-Version-and-Edition) | [Development, Test and Production Environments](Development,-Test-and-Production-Environments) Next |
--- | --- | ---