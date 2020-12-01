| Previous [Configure Sysadmin Accounts](Configure-Sysadmin-Accounts) | [Manual Configuration](#manual-configure-dba-non-sysadmin-group) | [Configure SA Account](Configure-SA-Account) Next |
--- | --- | ---

FineBuild can configure the DBA Non-Sysadmin Group permissions that are needed by SQL Server.

The DBA Non-Sysadmin group allows the DBA to perform most day-to-day tasks without the need for privileged access.  It is an important part of a [Separation of Duties](http://www.csoonline.com/article/2123120/it-audit/separation-of-duties-and-it-security.html) framework.

## Security Compliance

DBA Non-Sysadmin Group configuration helps to provide Separation of Duties for SQL Server.  If you setup [Security Compliance](Security-Compliance) then DBA Non-Sysadmin Group configuration will always be implemented.

## FineBuild Configure DBA Non-Sysadmin Group

The DBA Non-Sysadmin Group configuration relates to Process Id **5CC** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupNonSAAccounts: | Yes | Yes | N/A |
| SQL2017 | /SetupNonSAAccounts: | Yes | Yes | N/A |
| SQL2016 | /SetupNonSAAccounts: | Yes | Yes | N/A |
| SQL2014 | /SetupNonSAAccounts: | Yes | Yes | N/A |
| SQL2012 | /SetupNonSAAccounts: | Yes | Yes | N/A |
| SQL2008R2 | /SetupNonSAAccounts: | Yes | Yes | N/A |
| SQL2008 | /SetupNonSAAccounts: | Yes | Yes | N/A |
| SQL2005 | /SetupNonSAAccounts: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigNonSAAccounts:_ can also be used.

FineBuild also uses the following parameters to help Configure DBA Non-Sysadmin Group:

| Prameter | Default Value | Description |
--- | --- | ---
| /GroupDBANonSA: | GBGGDBAN01 |  DBA Team Non-Sysadmin group |

FineBuild will automatically grant the necessary rights to the DBA Non-Sysadmin group.

[Top](Configure-DBA-Non-Sysadmin-Group)

----

## Manual Configure DBA Non-Sysadmin Group

The following steps show what you would have to do for manual DBA Non-Sysadmin Group configuration.  FineBuild does all of this work for you automatically.

1) Set _User Mappings_ to allow use of the _db_datareader_ role in all databases
 
   The _/GroupDBANonSA:_ group is given _dbDatareader_ rights in the _model_ database.  

   This will mean it will automatically have _dbDatareader_ rights in any other database that is created after this point.  However, if a database is attached rather than created, the DBA must ensure that the _/GroupDBANonSA:_ group has _db_datareader_ rights in that database

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ConfigureAccounts/ConfigureDBANon-Sysadmin Group/dbDatareader.png|alt=dbDatareader Role]]

2) In the msdb database, create the _DBA_NonAdmin_ role to act as a container for permissions  

   Navigate to _Database Roles_, right-click and select _New Database Role_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ConfigureAccounts/ConfigureDBANon-Sysadmin Group/NewRole.png|alt=New Role]]

3) Set the following values, and then click the _Add_ button

   | Option | Value |
   --- | ---
   | Role name | DBA_NonAdmin |
   | Owner | dbo |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ConfigureAccounts/ConfigureDBANon-Sysadmin Group/DBANonAdminName.png|alt=DBA Non-Sysadmin Role Name]]

4) Enter the DBA Non-sysadmin group name and click _OK_

   When you return to the Database Role window, click _OK_ to save the new role

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ConfigureAccounts/ConfigureDBANon-Sysadmin Group/CreateRole.png|alt=Create Role]]

5) Add the DBA_NonAdmin group to the following roles

   | Role Name |
   --- |
   | db_ssisoperator |
   | SQLAgentOperatorRole |
   | ServerGroupReaderRole |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ConfigureAccounts/ConfigureDBANon-Sysadmin Group/DBANonAdminRoles.png|alt=DBA Non-Sysadmin Roles]]

6) Right-click on the instance and select _Properties_

   Select the _Permissions_ page, select the _DBA_NonAdmin_ login and set the following values

   | Permission | Action |
   --- | ---
   | Alter trace | Selected |
   | View any database | Selected |
   | View any definition | Selected |
   | View server state | Selected |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ConfigureAccounts/ConfigureDBANon-Sysadmin Group/DBANonAdminRights.png|alt=DBA Non-Sysadmin Rights]]

7) Click _OK_ to save the changes
 
[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure Sysadmin Accounts](Configure-Sysadmin-Accounts) | [Top](Configure-DBA-Non-Sysadmin-Group) | [Configure SA Account](Configure-SA-Account) Next |
--- | --- | ---