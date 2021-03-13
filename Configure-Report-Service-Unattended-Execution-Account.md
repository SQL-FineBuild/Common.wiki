| Previous [Configure Report Services Administration Accounts](Configure-Report-Services-Administration-Accounts) | [Manual Configuration](#manual-configure-report-services-unattended-execution-account) | [Setup RS Email Account](Setup-RS-Email-Account) Next |
--- | --- | ---

FineBuild can configure the Unattended Execution account used by Report Services.  The unattended execution account is used by scheduled reports to connect to SQL Server, and for some other purposes in Report Services.

## FineBuild Configure Report Services Unattended Execution Account

The Report Services Unattended Execution Account configuration relates to Process Id **4RAM**, and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupRSExec: | Yes | Yes | N/A |
| SQL2017 | /SetupRSExec: | Yes | Yes | N/A |
| SQL2016 | /SetupRSExec: | Yes | Yes | N/A |
| SQL2014 | /SetupRSExec: | Yes | Yes | N/A |
| SQL2012 | /SetupRSExec: | Yes | Yes | N/A |
| SQL2008R2 | /SetupRSExec: | Yes | Yes | N/A |
| SQL2008 | /SetupRSExec: | Yes | Yes | N/A |
| SQL2005 | /SetupRSExec: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigRSExec:_ can also be used.

FineBuild also uses the following parameters to help Configure the Report Services Unattended Execution Account:

| Parameter | Default Value | Description |
--- | --- | ---
| /RSExecAccount: | _none_ | Unattended Execution Account name.  This must be a Domain account in the form _domain\account_ |
| /RSExecPassword: | _none_ | Unattended Execution Account password |

FineBuild will automatically configure the Report Services Unattended Execution Account.

[Top](Configure-Report-Services-Unattended-Execution-Account)

----

## Manual Configure Report Services Unattended Execution Account

The following steps show what you would have to do for manual Report Services Unattended Execution Account configuration.  FineBuild does all of this work for you automatically.

1) Start Report Services Configuration Manager

   Navigate to Start Menu -> Microsoft SQL Server -> Configuration Tools -> Report Services Configuration Manager.  

   Click _Connect_ to connect to Report Services

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/UnattendedExecution/RSConnect.png|alt=Start Report Manager]]

2) Select _Execution Account_

   Enter the following values, and then click _Apply_

   | Item | Value |
   --- | ---
   | Specify an execution account | Checked |
   | Account | _RSExecAccount_ value |
   | Password | _RSExecPassword_ value |
   | Confirm Password | _RSExecPassword_ value |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/UnattendedExecution/ExecutionAccount.png|alt=Set Execution Account]]

3) Click _Exit_ to close Report services Configuration Manager

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/UnattendedExecution/SaveConfig.png|alt=Save Configuration]]
 
[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure Report Services Administration Accounts](Configure-Report-Services-Administration-Accounts) | [Top](Configure-Report-Services-Unattended-Execution-Account) | [Setup RS Email Account](Setup-RS-Email-Account) Next |
--- | --- | ---