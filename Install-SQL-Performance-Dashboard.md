| Previous [Install Master Data Services](Install-Master-Data-Services) | [Manual Install](#manual-sql-performance-dashboard-install) | [Install System Views Map](Install-System-Views-Map) Next |
--- | --- | ---

FineBuild can install and configure SQL Performance Dashboard as part of the SQL Server install process.  If you do not want to include SQL Performance Dashboard in your FineBuild install, then do not download it.

**SQL Performance Dashboard** was produced by Microsoft.  It was chosen to be included in FineBuild because it provides a number of Custom Reports that assist the management of SQL Server.

| Item | Location |
--- | ---
| SQL Performance Dashboard home page | https://techcommunity.microsoft.com/t5/sql-server-support/sql-server-2005-performance-dashboard-reports/ba-p/315415 |
| SQL Performance Dashboard download for SQL 2012 | https://www.microsoft.com/en-us/download/details.aspx?id=29063 |
| SQL Performance Dashboard download for SQL 2005 | The download for the SQL 2005 Performance Dashboard is no longer available |
| SQL Performance Dashboard tutorial | https://www.sql-server-performance.com/bm-performance-dashboard-2005/ |
| SQL Performance Dashboard tutorial | https://solutioncenter.apexsql.com/how-to-troubleshoot-sql-server-performance-problems-using-the-ssms-performance-dashboard/ |
| SQL Performance Dashboard video | https://www.youtube.com/watch?v=cVdfhBVmeig |

## FineBuild SQL Performance Dashboard Install
Automated silent installation of SQL Performance Dashboard is performed by Process Id **4SG** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupPerfDash: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstPerfDash:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install SQL Performance Dashboard:

| Parameter | SQL Version |  Default Value | Description |
--- | --- | --- | ---
| /PerfDashmsi: | SQL 2012 and above | SQLServer2012_PerformanceDashboard.msi | Name of SQL Performance Dashboard install file |
| /PerfDashmsi: | Other versions | SQLServer2005_PerformanceDashboard.msi | Name of SQL Performance Dashboard install file |

SQL Performance Dashboard will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
  /SetupSQLTools:Yes
```
The original version of SQL Performance Dashboard was designed for SQL 2005, but can be used for SQL 2008 and SQL 2008 R2.  However, if used on SQL 2008 or SQL 2008 R2 it will not show details of Wait types introduced with these versions.  A new version of Performance Dashboard is available for SQL 2012.

The FineBuild install for Performance Dashboard includes the following:

* [SQL Performance Dashboard Install](#sql-performance-dashboard-install)
* [Make Reports Available to SQL Server](#make-reports-available-to-sql-server)

[Top](Install-SQL-Performance-Dashboard)

----

## Manual SQL Performance Dashboard Install
The following steps show what you would have to do to install SQL Performance Dashboard manually.  FineBuild does all of this work for you automatically.

### SQL Performance Dashboard Install
1) Navigate to the _Additional Components_ folder

   Double-click on the relevant file:

   | Platform | File |
   --- | ---
   | SQL2012 and above | SQLServer2012_PerformanceDashboard.msi |
   | SQL2005, SQL2008, SQL2008R2 | SQLServer2005_PerformanceDashboard.msi |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Explorer.png|alt=Explorer]]

2) The Welcome screen is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Welcome.png|alt=Welcome]]

3) Accept the License agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash License.png|alt=License]]

4) Enter the Registration Information

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Registration.png|alt=Registration]]

5) Accept the Feature Selection

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Feature.png|alt=Feature Selection]]

6) Setup is ready to install

   Click _Install_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Ready.png|alt=Ready to Install]]

7) The install has completed successfully

   Click _Finish_ to end

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Complete.png|alt=Complete]]

### Make Reports Available to SQL Server
A number of components have to be installed on SQL Server.

1) The performance dashboard reports must be made available to the DBA

   Copy all report files (.rdl) as described below:

   | Source | Destination |
   --- | ---
   | C:\Program Files\Microsoft SQL Server\90\Tools\PerformanceDashboard | E:\DBAFiles\SQL Server Management Studio\Custom Reports |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Copy.png|alt=Copy Reports]]

2) If you are installing SQL Performance Dashboard for SQL 2008 or SQL 2008 R2

   The _setup.sql_ file must be updated because the name of the item used to hold CPU usage has been changed

   Edit _C:\Program Files\Microsoft SQL Server\90\Tools\PerformanceDashboard\setup.sql_ and make the following change:

   | Old Value | New Value |
   --- | ---
   | cpu_ticks / convert(float, cpu_ticks_in_ms) | ms_ticks |

3) Run the SQL script _setup.sql_ from the _C:\Program Files\Microsoft SQL Server\90\Tools\PerformanceDashboard_ folder

   This process must be done for every SQL Server instance that is installed

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/PerformanceDashboard/PerfDash Setup.png|alt=Instance Setup]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Master Data Services](Install-Master-Data-Services) | [Top](Install-SQL-Performance-Dashboard) | [Install System Views Map](Install-System-Views-Map) Next |
--- | --- | ---