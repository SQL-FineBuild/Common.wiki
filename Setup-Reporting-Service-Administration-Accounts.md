| Previous [Backup Reporting Service Encryption Keys](Backup-Reporting-Service-Encryption-Keys) | [Manual Configuration](#manual-configure-reporting-service-administration-accounts) | [Configure Reporting Service Unattended Execution Account](Configure-Reporting-Service-Unattended-Execution-Account) Next |
--- | --- | ---

FineBuild can configure the Administration accounts that are needed by the Reporting Service.  Thios applies to both SSRS and PowerBI.

When Reporting Service is installed, the Windows local Administrators group has authority to perform all tasks.  This section replaces the local Administrators group with the DBA sysadmin group.  It also adds the DBA Non-Admin group to the _System User_ group, giving this group read-only rights to many aspects of the Reporting Service.

It is not possible to prevent members of the local Administrators group making their own changes to Reporting Service security.  However, if the local Administrators group was reinstated into Reporting Services, this would be apparent during a security audit.

## Security Compliance

Reporting Service Administration Accounts configuration helps to focus Reporting Service administration rights on to the DBA Team.  If you setup [Security Compliance](Security-Compliance) then Reporting Service Administration Accounts configuration will always be implemented.

## FineBuild Configure Reporting Services Administration Accounts

The Reporting Services Administration Accounts configuration relates to Process Id **4RAM** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupRSAdmin: | Yes | Yes | N/A |
| SQL2017 | /SetupRSAdmin: | Yes | Yes | N/A |
| SQL2016 | /SetupRSAdmin: | Yes | Yes | N/A |
| SQL2014 | /SetupRSAdmin: | Yes | Yes | N/A |
| SQL2012 | /SetupRSAdmin: | Yes | Yes | N/A |
| SQL2008R2 | /SetupRSAdmin: | Yes | Yes | N/A |
| SQL2008 | /SetupRSAdmin: | Yes | Yes | N/A |
| SQL2005 | /SetupRSAdmin: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigRSAdmin:_ can also be used.

FineBuild also uses the following parameters to help Configure Reporting Service Administration Accounts:

| Parameter | Default Value | Description |
--- | --- | ---
| /GroupDBA: | _none_ | Number of User Accounts to process |
| /GroupDBANonSA: | _none_ | Name of Windows Account to add to SQL Server |

FineBuild will automatically configure the Report Services Administration Accounts.

[Top](Configure-Reporting-Services-Administration-Accounts)

----

## Manual Configure Reporting Service Administration Accounts

The following steps show what you would have to do for manual Reporting Services Administration Accounts configuration.  FineBuild does all of this work for you automatically.

1) Start Report Manager  

   This can be done by starting Internet Explorer and typing the URL _http://localhost/reports_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/ReportManagerStart.png|alt=Start Report Manager]]

2) Click on _Site Settings_

   Next, click on _New Role Assignment_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/NewRoleAssignment.png|alt=New Role Assignment]]

3) Enter the name of the DBA sysadmin group and set the role as _System Administrator_

   Click _OK_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/SystemAdmin.png|alt=Set System Administrator]]

4) Check the local Administrators group (BUILTIN\Administrators)

   Click on _Delete_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/DeleteBuiltinAdmin.png|alt=Delete BUILTIN Administrator]]

   Click _OK_ to conform the deletion

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/DeleteConfirm.png|alt=Confirm Delete]]

5) Repeat steps 2) and 3)

   This time specify the DBA Non-Admin group and the role _System User_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/SystemUser.png|alt=Set System User]]

6) Click on _Home_ and on _Properties_

   Click on _New role Assignment_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/ContentRoleAssignment.png|alt=New Role Assignment]]

7) Enter the name of the DBA sysadmin group and set the role as _Content Manager_

   Click _OK_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/AdministrationAccounts/ContentManager.png|alt=Confirm Assignment]]

8) Remove the local Administrators group from the Content Manager role 

9) Report Manager can now be closed
 
[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Backup Reporting Service Encryption Keys](Backup-Reporting-Service-Encryption-Keys) | [Top](Configure-Reporting-Services-Administration-Accounts) | [Configure Reporting Service Unattended Execution Account](Configure-Reporting-Service-Unattended-Execution-Account) Next |
--- | --- | ---