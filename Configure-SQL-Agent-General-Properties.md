| Previous [Configure SQL Agent Properties](Configure-SQL-Agent-Properties) | [Manual Configuration](#manual-configure-sql-agent-general-properties) | [Configure SQL Agent Advanced Properties](Configure-SQL-Agent-Advanced-Properties) Next |
--- | --- | ---

FineBuild can Configure the General Properties available in SSMS for the SQL Server Agent.

The SQL Agent General properties should be set as shown below.

## FineBuild Configure SQL Agent General Properties

The SQL Agent General Properties configuration relates to Process Id **5BE** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupSQLAgent: | Yes | Yes | N/A |
| SQL2017 | /SetupSQLAgent: | Yes | Yes | N/A |
| SQL2016 | /SetupSQLAgent: | Yes | Yes | N/A |
| SQL2014 | /SetupSQLAgent: | Yes | Yes | N/A |
| SQL2012 | /SetupSQLAgent: | Yes | Yes | N/A |
| SQL2008R2 | /SetupSQLAgent: | Yes | Yes | N/A |
| SQL2008 | /SetupSQLAgent: | Yes | Yes | N/A |
| SQL2005 | /SetupSQLAgent: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigSQLAgent:_ can also be used.

[Top](Configure-SQL-Agent-General-Properties)

----

## Manual Configure SQL Agent General Properties

The following steps show what you would have to do for manual SQL Agent General Properties configuration.  FineBuild does all of this work for you automatically.

1) Select the _General_ tab

   Set the following General properties:

   | Property | Value |
   --- | ---
   | Autostart SQL Server | clear |
   | Autostart SQL Server Agent | cear |

   Automatic service restart using SQL Server Agent requires that the service account has local Administrators authority, which is not desired.  Instead, automatic restart of services is performed in a more flexible manner using [Configure SQL Service Recovery](Configure-SQL-Service-Recovery).

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureSQLAgentProperties/GeneralProperties/General.png|alt=General]]

2) Click _OK_ to save any changes made

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SQL Agent Properties](Configure-SQL-Agent-Properties) | [Top](Configure-SQL-Agent-General-Properties) | [Configure SQL Agent Advanced Properties](Configure-SQL-Agent-Advanced-Properties) Next |
--- | --- | ---