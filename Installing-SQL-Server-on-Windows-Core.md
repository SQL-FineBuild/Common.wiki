| Previous [Administration Server Role](Administration-Server-Role) | [Install SQL Server Using Altiris](Install-SQL-Server-Using-Altiris) Next |
--- | ---

SQL FineBuild can install SQL Server (clustered or unclustered) on a server running Windows Server Core for Windows 2008 R2 or above.

Microsoft does not support SQL Server 2008 R2 or below on any version of Server Core, so if you wish to use this environment you need to accept the potential risks involved. 

Installing SQL Server 2012 or above on Windows 2012 or above Server Core is supported by Microsoft.

Regardless of which version of SQL Server you intend to use, the following are recommended if you are installing on Windows Server Core:

* The built-in _[SCONFIG](https://docs.microsoft.com/en-us/windows-server/get-started/sconfig-on-ws2016)_ tool to help prepare the server.
* [http://www.itprotoday.com/management-mobility/q-how-can-i-create-windows-server-2008-cluster-command-line](http://www.itprotoday.com/management-mobility/q-how-can-i-create-windows-server-2008-cluster-command-line) if you need to prepare a Windows Server Core cluster.

If the user is not familiar with SQL FineBuild, it is strongly recommended that experience is gained using FineBuild on a normal operating system before running SQL FineBuild on Windows Server Core.

All SQL FineBuild options available for a normal install are also available for an install on Windows Server Core.  However, the following options are applied regardless of any parameters supplied to SQL FineBuild, because the relevant components cannot be installed on a Windows Server Core system.

| Parameter | Description |
--- | ---
| /SetupSQLTools:NO | SQL Server client tools cannot be installed on Windows Server Core |
| /SetupProcExp:NO | Process Explorer cannot be installed on Windows Server Core because the install media is held in a Zip file and support for Zip files does not exist on Windows Server Core |
| /SetupProcMon:NO | Process Monitor cannot be installed on Windows Server Core because the install media is held in a Zip file and support for Zip files does not exist on Windows Server Core |
| /SetupDQ:NO | Data Quality Services cannot be installed on Windows Server Core |
| /SetupMDS:NO | Master Data Services cannot be installed on Windows Server Core |
| /SetupSQLRS:NO | SSRS cannot be installed on Windows Server Core |

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2018. [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Administration Server Role](Administration-Server-Role) | [Top](Installing-SQL-Server-on-Windows-Core) | [Install SQL Server Using Altiris](Install-SQL-Server-Using-Altiris) Next |
--- | --- | ---