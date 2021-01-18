| Previous [Install Report Viewer](Install-Report-Viewer) | [Manual Install](#manual-sql-server-2005-backward-compatibility-install) | Install SQL Compact Edition Next |
--- | --- | ---

FineBuild can install and configure the SQL Server 2005 Backward Compatibility as part of the SQL Server install process.  If you do not want to include SQL Server 2005 Backward Compatibility in your FineBuild install, then do not download it.

**SQL Server 2005 Backward Compatibility** is written by Microsoft.  It was chosen to be included in FineBuild because it allows legacy DMO applications to run and is a pre-requisite for DTS Designer support.

SQL2005 Backward Compatibility is no longer supported by Microsoft.

| Item | Location |
--- | ---
| SQL Server 2005 Backward Compatibility home page | There is no Home Page for SQL 2005 Backward Compatibility |
| SQL Server 2005 Backward Compatibility download | https://web.archive.org/web/20150919154413/http://download.microsoft.com/download/3/1/6/316FADB2-E703-4351-8E9C-E0B36D9D697E/SQLServer2005_BC.msi |

## FineBuild SQL Server 2005 Backward Compatibility Install

This feature is installed automatically by the Microsoft SQL Server install for most editions of SQL Server, but is not included in the 32-bit install for SQL Server 2008 and above, so therefore only the x86 download is given.

Automated silent installation of SQL Server 2005 Backward Compatibility is performed by Process Id **4AF** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupSQLBC: | Yes | Yes | Yes |
| SQL2017 | /SetupSQLBC: | Yes | Yes | Yes |
| SQL2016 | /SetupSQLBC: | Yes | Yes | Yes |
| SQL2014 | /SetupSQLBC: | Yes | Yes | Yes |
| SQL2012 | /SetupSQLBC: | Yes | Yes | Yes |
| SQL2008R2 | /SetupSQLBC: | Yes | Yes | Yes |
| SQL2008 | /SetupSQLBC: | Yes | Yes | Yes |
| SQL2005 | /SetupSQLBC: | Yes | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/InstSQLBC:_ can also be used.

FineBuild also uses the following parameters to help install SQL Server 2005 Backward Compatibility:

| Parameter |  Default Value | Description |
--- | --- | ---
| /SQLBCmsi: | SQLServer2005_BC.msi | Name of SQL Server 2005 Backward Compatibility install file |

SQL Server 2005 Backward Compatibility will always be installed if you [Install DTS Designer](Install-DTS-Designer). 

The FineBuild install for SQL Server 2005 Backward Compatibility includes the following:

* Perform a SQL Server 2005 Backward Compatibility install

[Top](Install-SQL-Server-2005-Backward-Compatibility)

----

## Manual SQL Server 2005 Backward Compatibility Install

The following steps show what you would have to do to install SQL Server 2005 Backward Compatibility manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on _SQLServer2005_BC.msi_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCExplorer.png|alt=Explorer]]

2) The Welcome window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCWelcome.png|alt=Welcome]]

3) Accept the License Agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCLicense.png|alt=License]]

4) Accept the Registration information

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCRegistration.png|alt=Registration]]

5) Select all Features

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCFeatures.png|alt=Features]]

6) Setup is ready to begin installation

   Click _Install_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCReady.png|alt=Ready to Install]]

7) Various progress messages are produced

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCProgress.png|alt=Progress]]

8) Setup has completed

   Click _Finish_ to end

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SQL2005BackwardCompatibility/SQL2005BCComplete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Report Viewer](Install-Report-Viewer) | [Top](Install-SQL-Server-2005-Backward-Compatibility) | Install SQL Compact Edition Next |
--- | --- | ---