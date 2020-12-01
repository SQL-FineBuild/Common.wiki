| Previous [Configure SQL Network Protocols](Configure-SQL-Network-Protocols) | [Manual Configuration](#manual-service-account-name-configuration) | [Configure SQL Startup Parameters](Configure-SQL-Startup-Parameters) Next |
--- | --- | ---

FineBuild can configure Service account names for accounts that cannot be specified during the SQL Server install.

This section is only relevant if SQL Server has been installed as a cluster.  The Microsoft SQL Server cluster install process does not allow all of the service account names to be specified.  This section deals with changing the service account names for the following services so they use the required accounts.

* SQL Server Browser
* SQL Server Full Text Launcher
* SQL Server Integration Services

## FineBuild Service Account name configuration

Automated silent Service Account name configuration relates to Process Id **5AC** and will always be performed if SQL Server has been installed as a cluster.

FineBuild also uses the following parameters to help configure the SQL Startup Parameters:

| Parameter | Default | Description |
--- | --- | ---
| /IsSvcAccount: | _none_ | Service Account name for Integration Services |
| /IsSvcPassword: | _none_ | Service Account password for Integration Services |

[Top](Configure-Service-Account-Names)

----

## Manual Service Account Name Configuration

The following steps show what you would have to do for manual Service Account name configuration.  FineBuild does all of this work for you automatically.

1) Right-click on one of the services above that needs to have its Service Account name changed and select _Properties_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ServiceConfiguration/ConfigureServiceAccountNames/ServiceAccountSelect.png|alt=Select Service Account]]

2) Click on _Browse_, located beside the _Account Name_ box

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ServiceConfiguration/ConfigureServiceAccountNames/ServiceAccountProperties.png|alt=Service Account Properties]]

3) Use the process [Find User on Domain](Find-User-on-Domain) with the User Name for _/IsSvcAccount:_ to configure the service account for Integration Services

4) Type and confirm the Password.  Click _OK_ to continue

   SQL Server will then change the Service account name for the service, and update any required folder and registry permissions needed for the new account.  The password should be recorded in the [DBA Password Store](DBA-Password-Store)

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ServiceConfiguration/ConfigureServiceAccountNames/ServiceAccountPassword.png|alt=Service Account Password]]

5) Some services may ask you to confirm if it is OK to restart it

   Click _Yes_ if a message similar to the one below is given

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ServiceConfiguration/ConfigureServiceAccountNames/ServiceAccountConfirm.png|alt=Confirm Service Account]]

6) Repeat the above process for any other services that need to have their Service Account name changed, using the new Service Account name and password for the service

7) Exit the SQL Server Configuration Manager using _File -> Exit_

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SQL Network Protocols](Configure-SQL-Network-Protocols) | [Top](Configure-Service-Account-Names) | [Configure SQL Startup Parameters](Configure-SQL-Startup-Parameters) Next |
--- | --- | ---