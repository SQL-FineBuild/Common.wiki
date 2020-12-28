| Previous [Configure SQL Instance Connection Properties](Configure-SQL-Instance-Connection-Properties) | [Manual Configuration](#manual-configure-sql-instance-database-properties) | [Configure SQL Instance Advanced Properties](Configure-SQL-Instance-Advanced-Properties) Next |
--- | --- | ---

FineBuild can Configure Database Properties of the SQL Server Instance.

The SQL Instance Database properties should be reviewed to confirm that they have not been changed from the default values shown.

## FineBuild Configure SQL Instance Database Properties

The SQL Instance Database Properties configuration relates to Process Id **5BD** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupSQLInst: | Yes | Yes | N/A |
| SQL2017 | /SetupSQLInst: | Yes | Yes | N/A |
| SQL2016 | /SetupSQLInst: | Yes | Yes | N/A |
| SQL2014 | /SetupSQLInst: | Yes | Yes | N/A |
| SQL2012 | /SetupSQLInst: | Yes | Yes | N/A |
| SQL2008R2 | /SetupSQLInst: | Yes | Yes | N/A |
| SQL2008 | /SetupSQLInst: | Yes | Yes | N/A |
| SQL2005 | /SetupSQLInst: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigSQLInst:_ can also be used.

FineBuild also uses the following parameters to help configure SQL Database Properties:

| Parameter | Default | Description |
--- | --- | ---
| /VolData: | | Drive letter for database data files.  See [/Vol... Parameters](FineBuild-Run-Time-Parameters#vol-parameters) |
| /VolLog: | | Drive letter for database log files.  See [/Vol... Parameters](FineBuild-Run-Time-Parameters#vol_parameters) |
| /DirSQL: | SQLFiles | High-level folder name for SQL Server files |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/Drv...:_ can also be used.

The _/VolData:_, _/VolLog:_ and _/DirSQL:_ parameters are used during the SQL Server install process to define the folders used for database files, as shown below:

| Model | Example |
--- | ---
| _/VolData:_ \ _/DirSQL:_ \MSSQL.MSSQLSERVER.Data | J:\SQLFiles\MSSQL.MSSQLSERVER.Data |
| _/VolLog:_ \ _/DirSQL:_ \MSSQL.MSSQLSERVER.Log | K:\SQLFiles\MSSQL.MSSQLSERVER.Log |

[Top](Configure-SQL-Instance-Database-Properties)

----

## Manual Configure SQL Instance Database Properties

The following steps show what you would have to do for manual SQL Instance Database Properties configuration.  FineBuild does all of this work for you automatically.

1) Select the _Database_ tab

   The Database properties should not be changed from the default values shown.  For a named instance user the instance name in place of _MSSQLSERVER_

   | Property | Example |
   --- | ---
   | Data | J:\SQLFiles\MSSQL.MSSQLSERVER.Data |
   | Log | K:\SQLFiles\MSSQL.MSSQLSERVER.Log |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureSQLInstanceProperties/Database/DBTab.png|alt=Database Properties]]

2) Click _OK_ to save any changes made

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SQL Instance Connection Properties](Configure-SQL-Instance-Connection-Properties) | [Top](Configure-SQL-Instance-Database-Properties) | [Configure SQL Instance Advanced Properties](Configure-SQL-Instance-Advanced-Properties) Next |
--- | --- | ---