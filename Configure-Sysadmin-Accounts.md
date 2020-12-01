| Previous [Configure Standard Accounts](Configure-Standard-Accounts) | [Manual Configuration](#manual-configure-sysadmin-accounts) | [Configure DBA Non-Sysadmin Group](Configure-DBA-Non-Sysadmin-Group) Next |
--- | --- | ---

FineBuild can configure the Sysadmin accounts that are needed by SQL Server.

Details of the accounts that are given _sysadmin_ rights are given below:

| Account Description |
--- |
| Account that is running the SQL FineBuild install process |
| DBA Team Sysadmin group |
| SQL Server Service account |
| SQL Agent Service account |

## Security Compliance

Sysadmin Accounts configuration helps to focus SQL DB Engine administration rights on to the DBA Team.  If you setup [Security Compliance](Security-Compliance) then Sysadmin Accounts configuration will always be implemented.

## FineBuild Configure Sysadmin Accounts

The Sysadmin Accounts configuration relates to Process Id **5CB** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupSAAccounts: | Yes | Yes | N/A |
| SQL2017 | /SetupSAAccounts: | Yes | Yes | N/A |
| SQL2016 | /SetupSAAccounts: | Yes | Yes | N/A |
| SQL2014 | /SetupSAAccounts: | Yes | Yes | N/A |
| SQL2012 | /SetupSAAccounts: | Yes | Yes | N/A |
| SQL2008R2 | /SetupSAAccounts: | Yes | Yes | N/A |
| SQL2008 | /SetupSAAccounts: | Yes | Yes | N/A |
| SQL2005 | /SetupSAAccounts: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigSAAccounts:_ can also be used.

FineBuild also uses the following parameters to help Configure Sysadmin Accounts:

| Parameter | Default Value | Description |
--- | --- | ---
| /GroupDBA: | GBGGDBAS01 |  DBA Team Sysadmin group |
| /SQLSvcAccount: | _none_ |SQL Server Service account |
| /AgtSvcAccount: | _none_ |SQL Agent Service account |

FineBuild will automatically give these accounts _sysadmin_ rights in SQL Server.

[Top](Configure-Sysadmin-Accounts)

----

## Manual Configure Sysadmin Accounts

The following steps show what you would have to do for manual Sysadmin Accounts configuration.  FineBuild does all of this work for you automatically.

The same process is used to configure all of these accounts.  When the accounts are added to SQL Server in [Configure Standard Accounts](Configure-Standard-Accounts), the following additional step should also be performed.

1) Set the Server Role to _sysadmin_

   Perform this task for the following accounts

   * _/GroupDBA:_ DBA Sysadmin group 
   * SQL Server service accounts

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ConfigureAccounts/ConfigureSysadminAccounts/SSMSSysadmin.png|alt=SSMS Sysadmin]]
 
[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure Standard Accounts](Configure-Standard-Accounts) | [Top](Configure-Sysadmin-Accounts) | [Configure DBA Non-Sysadmin Group](Configure-DBA-Non-Sysadmin-Group) Next |
--- | --- | ---