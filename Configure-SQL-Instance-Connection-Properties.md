| Previous [Configure SQL Instance Security Properties](Configure-SQL-Instance-Security-Properties) | [Manual Configuration](#manual-configure-sql-instance-connection-properties) | [Configure SQL Instance Database Properties](Configure-SQL-Instance-Database-Properties) Next |
--- | --- | ---

FineBuild can Configure Connection Properties of the SQL Server Instance.

The SQL Instance Connection properties should be reviewed to confirm that they have not been changed from the default values shown.

## FineBuild Configure SQL Instance Connection Properties

The SQL Instance Connection Properties configuration relates to Process Id **5BD** and is controlled by the parameters below:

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

[Top](Configure-SQL-Instance-Connection-Properties)

----

## Manual Configure SQL Instance Connection Properties

The following steps show what you would have to do for manual SQL Instance Connection Properties configuration.  FineBuild does all of this work for you automatically.

1) Select the _Connections_ tab

   The Connections properties should not be changed from the default values shown

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureSQLInstanceProperties/Connection/Connections.png|alt=Connection Properties]]

2) Click _OK_ to save any changes made

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SQL Instance Security Properties](Configure-SQL-Instance-Security-Properties) | [Top](Configure-SQL-Instance-Connection-Properties) | [Configure SQL Instance Database Properties](Configure-SQL-Instance-Database-Properties) Next |
--- | --- | ---