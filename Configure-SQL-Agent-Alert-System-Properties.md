| Previous [Configure SQL Agent Advanced Properties](Configure-SQL-Agent-Advanced-Properties) | [Manual Configuration](#manual-configure-sql-agent-alert-system-properties) | [Configure SQL Agent Job System Properties](Configure-SQL-Agent-Job-System-Properties) Next |
--- | --- | ---

FineBuild can Configure the Alert System Properties available in SSMS for the SQL Server Agent.

The SQL Agent Alert System properties should be set as shown below.

## FineBuild Configure SQL Agent Alert System Properties

The SQL Agent Alert System Properties configuration relates to Process Id **5BE** and is controlled by the parameters below:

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

FineBuild also uses the following parameters to help configure SQL Agent Alert System Properties:

| Parameter | Default | Description |
--- | --- | ---
| /MailProfile: | Public DB Mail | Value of DB Mail profile |

[Top](Configure-SQL-Agent-Alert-System-Properties)

----

## Manual Configure SQL Agent Alert System Properties

The following steps show what you would have to do for manual SQL Agent Alert System Properties configuration.  FineBuild does all of this work for you automatically.

1) Select the _Alert System_ tab

   Set the following Alert System properties:

   | Property | Value |
   --- | ---
   | Replace Tokens | Enabled |

   If DB Mail is being configured, set the following values:

   | Property | Value |
   --- | ---
   | Mail system | Database Mail |
   | Mail profile | _/MailProfile:_ value |

   If SQL Mail is being configured (Valid for SQL 2005 and SQL 2008 only), set the following values:

   | Property | Value |
   --- | ---
   | Mail system | SQL Mail |
   | Mail profile | Microsoft Exchange Settings |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureSQLAgentProperties/AlertSystemProperties/AlertSystem.png|alt=Alert System]]

2) Click _OK_ to save any changes made

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SQL Agent Advanced Properties](Configure-SQL-Agent-Advanced-Properties) | [Top](Configure-SQL-Agent-Alert-System-Properties) | [Configure-SQL-Agent-Job-System-Properties](Configure-SQL-Agent-Job-System-Properties) Next |
--- | --- | ---