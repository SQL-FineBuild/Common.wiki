| Previous [Group Policy Management](Group-Policy-Management) | [Install Preparation](Documentation#InstallPreparation) Next |
--- | ---

Setup of SQL Server Certificates is not included in SQL FineBuild automated processing.

If it is required to use Encryption or register CLR assemblies on the SQL Server instance, a Certificate must be configured.  

Information about setting up Encryption for SSL connections to SQL Server is given at https://www.mssqltips.com/sqlservertip/3299/how-to-configure-ssl-encryption-in-sql-server.

1) Using SQL Server Configuration Manager, locate the _Protocols for MSSQLSERVER_

   Right-click on _Protocols for…_ and select _Properties_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLServerCertificates/Config Manager.png|alt=Configuration Manager]]

2) Specify the Certificate details as required for the specific instance

   It is normal that no certificates are required

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLServerCertificates/Certificate.png|alt=Certificate]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 -2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Group Policy Management](Group-Policy-Management) | [Top](SQL-Server-Certificates) | [Install Preparation](Documentation#InstallPreparation) Next |
--- | --- | ---