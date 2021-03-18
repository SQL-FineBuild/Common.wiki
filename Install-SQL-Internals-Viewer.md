| Previous [Install SQL Cache Manager](Install-SQL-Cache-Manager) | [Manual Install](#manual-sql-internals-viewer-install) | [Install Master Data Services](Install-Master-Data-Services) Next |
--- | --- | ---

FineBuild can install and configure the SQL Internals Viewer as part of the SQL Server install process.

**SQL Internals Viewer** was written by Danny Gould.  It was chosen to be included in FineBuild because it provides a SQL monitoring tool that looks into the SQL Server storage engine and database internals to see how data is physically allocated, organised and stored.

| Item | Location |
--- | ---
| SQL Internals Viewer home page | https://web.archive.org/web/20180501070057/https://archive.codeplex.com/?p=internalsviewer |
| SQL Internals Viewer download | https://internalsviewer.codeplex.com |
| SQL Internals Viewer introduction | https://www.sqlservercentral.com/articles/Product+Reviews/3200/<br/>The screenshots are from the original stand-alone version, not the current SSMS integrated version |
| SQL Internals Viewer User Guide | https://web.archive.org/web/20170116110245mp_/http://internalsviewer.codeplex.com/wikipage?title=User%20Guide&referringTitle=Home |

After downloading from the web archive site, the following additional steps are needed to make the install media available:

1) Browse the InternalsViewer.zip file

2) Navigate to the _InternalsViewer.zip\releases\6_ folder

3) Copy the _63a5bb29-1659-4fe3-b0da-6c10efb27f5a_ file to the _\Additional Components_ folder

4) Rename the _63a5bb29-1659-4fe3-b0da-6c10efb27f5a_ file to _InternalsViewerInstaller2008.msi_

5) Copy the _e544338c-5524-4212-b307-970aedb4a76c_ file to the _\Additional Components_ folder

6) Rename the _e544338c-5524-4212-b307-970aedb4a76c_ file to _InternalsViewerInstaller2005.msi_

SQL Internals Viewer can only be installed for SQL 2008 and SQL 2005.

## FineBuild SQL Internals Viewer Install

Automated silent installation of SQL Internals Viewer is performed by Process Id **4SE** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupIntViewer: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupIntViewer: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupIntViewer: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupIntViewer: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupIntViewer: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupIntViewer: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupIntViewer: | Yes | Yes | Yes |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupIntViewer: | Yes | Yes | Yes |
|         | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstIntViewer:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install SQL Internals Viewer:

| Parameter | SQL Version |  Default Value | Description |
--- | --- | --- | ---
| /IntViewermsi: | SQL 2008 | InternalsViewerInstaller2008.msi | Name of SQL Internals Viewer install file |
| /IntViewermsi: | SQL 2005 | InternalsViewerInstaller2005.msi | Name of SQL Internals Viewer install file |

SQL Internals Viewer can only be installed for SQL 2008 and SQL 2005.

The SQL Internals Viewer will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
  /SetupSQLTools:Yes
```
[Top](Install-SQL-Internals-Viewer)

----

## Manual SQL Internals Viewer Install

The following steps show what you would have to do to install the SQL Internals Viewer manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on _SqlInternalsViewerInstaller.msi_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/IntViewer/Explorer.png|alt=Explorer]]

2) The Welcome window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/IntViewer/Welcome.png|alt=Welcome]]

3) The install is complete

   Click _Close_ to end.  The Internals Viewer is shown as a menu item within SQL Server Management Studio, and it should automatically integrate into SSMS when SSMS is next started

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/IntViewer/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install SQL Cache Manager](Install-SQL-Cache-Manager) | [Top](Install-SQL-Internals-Viewer) | [Install Master Data Services](Install-Master-Data-Services) Next |
--- | --- | ---