| Previous [Configure SQL Instance Processor Properties](Configure-SQL-Instance-Processor-Properties) | [Manual Configuration](#manual-configure-sql-instance-security-properties) | [Configure SQL Instance Connection Properties](Configure-SQL-Instance-Connection-Properties) Next |
--- | --- | ---

FineBuild can Configure the Security Properties of the SQL Server Instance.

The only property that is normally set on this tab is _Logon auditing_.

If an "xp_cmdshell" proxy is required, please see [xp_cmdshell Proxy Account](xp_cmdshell-Proxy-Account).

## Security Compliance

SQL Instance Security Properties configuration helps to provide an audit of logon attempts to SQL Server.  If you setup [Security Compliance](Security-Compliance) then SQL Instance Security Properties configuration will always be implemented, with the _/AuditLevel:_ parameter set to 3 to audit all logins.

## FineBuild Configure SQL Instance Security  Properties

The SQL Instance Security Properties configuration relates to Process Id **5BD** and is controlled by the parameters below:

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

FineBuild also uses the following parameters to help configure SQL Instance Properties:

| Parameter | Default | Description |
--- | --- | ---
| /Auditlevel: | 2 | Defaults to _Failed logins only_ |
| /SecurityMode: | _blank_ | A blank value results in Windows Authentication only.  A value of _sql_ will use both SQL Server and Windows Authentication |

Valid values for AuditLevel are: 0 = No login audit; 1 = Log successful logins only; 2 = Log failed logins only; 3= Log all logins

[Top](Configure-SQL-Instance-Security-Properties)

----

## Manual Configure SQL Instance Security Properties

The following steps show what you would have to do for manual SQL Instance Security Properties configuration.  FineBuild does all of this work for you automatically.

1) Select the _Security_ tab

   Set the following Security property:

   | Option | Value |
   --- | ---
   | Login auditing | Failed logins only |


   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureSQLInstanceProperties/Security/Security.png|alt=Security Properties]]

2) Click _OK_ to save any changes made

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SQL Instance Processor Properties](Configure-SQL-Instance-Processor-Properties) | [Top](Configure-SQL-Instance-Security-Properties) | [Configure SQL Instance Connection Properties](Configure-SQL-Instance-Connection-Properties) Next |
--- | --- | ---