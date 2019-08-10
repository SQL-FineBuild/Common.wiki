| Previous [Configure SQL Instance Properties](Configure-SQL-Instance-Properties) | [Manual Configuration](#manual-configure-sql-instance-general-properties) | [Configure SQL Instance Memory Properties](Configure-SQL-Instance-Memory-Properties) Next |
--- | --- | ---
FineBuild can Configure the General Properties available in SSMS for the SQL Server Instance.

The SQL Instance General properties should be reviewed to confirm that the Edition of SQL Server that is installed is what you expect.

## FineBuild Configure SQL Instance General Properties

The SQL Instance General Properties configuration relates to Process Id **5BD** and is controlled by the parameters below:

| Parameter | Build | SQL2005 | SQL2008 | SQL2008 R2 | SQL2012 | SQL2014 | SQL2016 | SQL2017 |
--- | --- | --- | --- | --- | --- | --- | --- | ---
| SetupSQLInst | _FULL_ | Yes  | Yes | Yes | Yes | Yes | Yes | Yes |
| SetupSQLInst | _WORKSTATION_ | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| SetupSQLInst | _CLIENT_ | N/A | N/A | N/A | N/A | N/A | N/A | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _ConfigSQLInst_ can also be used.

[Top](Configure-SQL-Instance-General-Properties)

----

## Manual Configure SQL Instance General Properties

The following steps show what you would have to do for manual SQL Instance General Properties configuration.  FineBuild does all of this work for you automatically.

1) Select the _General_ tab

   The General properties should not be changed from the default values shown

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureSQLInstanceProperties/General/General.png|alt=General Properties]]

2) Click _OK_ to save any changes made

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SQL Instance Properties](Configure-SQL-Instance-Properties) | [Top](Configure-SQL-Instance-General-Properties) | [Configure SQL Instance Memory Properties](Configure-SQL-Instance-Memory-Properties) Next |
--- | --- | ---