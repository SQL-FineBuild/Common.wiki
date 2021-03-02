| Previous [xp_cmdshell Proxy Account](xp_cmdshell-Proxy-Account) | [Change Proxy Account Password](Change-Proxy-Account-Password) Next |
--- | ---

This section contains the following items:

* [SQL Agent Proxy Overview](#sql-agent-proxy-overview)
* [SQL Agent Proxy Planning](#sql-agent-proxy-planning)
  * [Recommended Approach](#recommended-approach)
  * [Alternative Approaches](#alternative-approaches)
* [SQL Agent Proxy Creation](#sql-agent-proxy-creation)
  * [Create the SQL Agent Job Proxy Credential](#create-the-sql-agent-job-proxy-credential)
  * [Associate Proxy with SQL Agent Subsystem](#associate-proxy-with-sql-agent-subsystem)
  * [Add Additional SQL Agent Subsystems to Proxy](#add-additional-sql-agent-subsystems-to-proxy)
  * [Authorise Job Owner account to use Proxy](#authorise-job-owner-account-to-use-proxy)
* [SQL Agent Proxy Use](#sql-agent-proxy-use)
  * [Associate Proxy with Job Steps](#associate-proxy-with-job-steps)

## SQL Agent Proxy Overview

The SQL Agent Proxy accounts allow users _without_ sysadmin authority to own and run SQL Agent jobs.  

The SQL Agent contains a number of subsystems, each one dedicated to a particular type of work.  A proxy account is required in order for an account without sysadmin authority to use these subsystems.

In practice, it is rare to create SQL Agent proxies before the server is handed over for application use.  Typically, SQL Agent proxies will be created during normal SQL Server use after user databases, logins, jobs, etc have been created.  The Application Support Team are often responsible for specifying the account name to be used for the SQL Agent proxy account, along with the Windows and SQL Server database roles it needs.

**Please note:** The terminology used in Microsoft documentation is sometimes inconsistent regarding the use of the terms Subsystem and Proxy
* A _SQL Agent Subsystem_ is the process that performs a particular type of work, such as running SSIS packages, etc
* A _Proxy_ is the authority used to access the Subsystem

[Top](SQL-Agent-Job-Proxy-Accounts)

---

## SQL Agent Proxy Planning

### Recommended Approach

The recommended approach is to configure one or more Proxies for each application that needs to run SQL Agent jobs.  Each Proxy would be a separate Windows account, and each account would be given the rights (file access, etc) needed for its tasks.

The account used for the Proxy should not have any _Administrator_ rights within Windows, and should not have _sysadmin_ rights within SQL Server.  This will allow application jobs to be run with a low privilege account, and will encapsulate all the authorities needed for the job within a single account.

### Alternative Approaches

* Using _xp_cmdshell_ Proxy for all SQL Agent Proxies

  It is possible to use the _##xp_cmdshell_proxy_account##_ credential for all SQL Agent proxies

  However, if the _xp_cmdshell_ proxy was used for all SQL Agent subsystem proxies, this would give unnecessary additional rights to the _xp_cmdshell_ proxy resulting in loss of [Separation of Responsibilities](Separation-of-Responsibilities)

* Use dedicated SQL Agent Proxy for each Subsystem

  This approach would result in one Proxy for each SQL Agent Subsystem.  All jobs that needed to use a proxy for that Subsystem would use the dedicated Proxy defined for that Subsystem

  The main problem with this approach is that each Proxy would require authorities for many applications.  It would become difficult to monitor what authorities a given proxy should have, and to remove these when no longer required.

  It would also fragment the authorities required by a given job, again leading to problems keeping track of the authorities needed

* The recommended approach is the most secure method of dealing with SQL Agent proxies

[Top](SQL-Agent-Job-Proxy-Accounts)

----

## SQL Agent Proxy Creation

### Create the SQL Agent Job Proxy Credential

The first step is to create a Credential for the SQL Agent Job Proxy.

Every Job Owner account should have a credential defined for it in order to both isolate and encapsulate the authorities required by a given job.

A credential links the Proxy account to a Windows account.  The Windows account should be given the required authorities (file access, etc) needed to do the tasks for which it will be used.

1) Start SQL Server Management Studio 

   For older versions of Windows, select Start -> Programs -> Microsoft SQL Server -> SQL Server Management Studio

   Connect to the instance, navigate to _Credentials_ and select _New Credential_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSNewCredential.png|alt=New Credential]]

2) Set the credential name to be the same as the Windows account name that will be used

   Click on the ellipses button by the _Identity_ field

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialName.png|alt=Credential Name]]

3) Set the Location to the domain, enter the job owner account, and then click _OK_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialAccount.png|alt=Credential Account]]

4) Type the password for the account, and then click _OK_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialPassword.png|alt=Credential Password]]

   Save the password in the [DBA Password Store](DBA-Password-Store).  If the password for a proxy ever needs to be changed, see [Change Proxy Account Password](Change-Proxy-Account-Password)

[Top](SQL-Agent-Job-Proxy-Accounts)

### Create the SQL Agent Job Proxy

The next stage is to create the SQL Agent account for the Proxy and link it to the Credential.  The processing in this section can be performed using the _spCreateAgentProxy_ stored procedure.

1) Navigate to _Logins_ and select _New Login_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialLogin.png|alt=Credential Login]]

2) Locate the required proxy account login in the normal manner

   Ensure that _Map to Credential_ is checked, and select the credential created for the account.  Click _Add_ to complete the mapping

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialMap.png|alt=Credential Map]]

3) Set the Default database to the application database

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialDatabase.png|alt=Credential Database]]

4) The next stage is to configure the proxy account so it can manage jobs

   Select the _User Mapping_ page.  Enable access to msdb, and grant use of the _SQLAgentUserRole_.  The SQLAgentUserRole authority is required both to allow the account to manage the jobs it owns, and to allow the associated credential to function as a SQL Agent proxy.  

   Refer to Books Online to decide if you also need to associate the proxy with the _SQLAgentReaderRole_ or _SQLAgentOperatorRole_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialRole.png|alt=Credential Role]]

5) Click on the ellipses in the _Default Schema_ column in the window above

   Type _dbo_, click on _Check Names_ then click _OK_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialSchema.png|alt=Credential Schema]]

6) Assign the database roles and default schema 

   Use the values specified by your Application Support Team for this account, then click _OK_ to save the new login

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/SSMSCredentialSave.png|alt=Save Credential]]

[Top](SQL-Agent-Job-Proxy-Accounts)

### Associate Proxy with SQL Agent Subsystem

The next stage is to associate the Proxy with an SQL Agent subsystem.  It is this association that creates the required proxies.  

1) Navigate to SQL Server Agent -> Proxies

   Right-click on the required subsystem (e.g. _Operating System (CmdExec)_) and select _New Proxy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyCreate.png|alt=Job Proxy Create]]

2) Type the name of the proxy

   This should be the same as the Credential and account name.  Click the ellipses button by the _Credential Name_ field

   If this proxy is to be used for other subsystems these can be specified in the list of subsystems, or they can be added separately as given in [Add Additional SQL Agent Subsystems to Proxy](#add-additional-sql-agent-subsystems-to-proxy)

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyName.png|alt=Job Proxy Name]]

3) Click _Browse_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyCredential.png|alt=Job Proxy Credential]]

4) Select the required credential name, and then click _OK_

   Click _OK_ again to return to the _New Proxy Account_ window

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyCredentialSelect.png|alt=Select Credential]]

5) The proxy must be associated with a SQL login to obtain the authorities it will use within SQL Server

   The proxy obtains the authorities it will use within Windows from the credential.  Select the _Principals_ page and click _Add_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyAssociate.png|alt=Associate Job Proxy]]

6) Set the _Principal type_ to _SQL Login_

   Select the login with the same name as the proxy.  This ensures that any authorities granted to the account are also available to the proxy

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyPrincipal.png|alt=Job Proxy Principal]]

7) Click _OK_ until you return to SQL Server Management Studio

[Top](SQL-Agent-Job-Proxy-Accounts)

### Add Additional SQL Agent Subsystems to Proxy

It may be that the Proxy needs to be added to multiple Subsystems, either at the time of creating the Proxy or at a later date

The quickest way to add additional SQL Agent subsystems to an existing proxy is to open the _Properties_ page for an existing Subsystem for the proxy, and add the new Subsystem

1) Start SQL Server Management Studio 

   Connect to the instance using Object Explorer, and then navigate to an existing subsystem for the proxy.  Right-click on the subsystem and select _Properties_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/AddProxyProperties.png|alt=Add Proxy Properties]]

2) Select the additional subsystems you want to add to the proxy

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/AddProxySubsystem.png|alt=Add Proxy Subsystem]]

[Top](SQL-Agent-Job-Proxy-Accounts)

### Authorise Job Owner account to use Proxy

The Job Owner account and the Proxy are two separate entities within SQL Server.  The Job Owner account must be authorised to use the Proxy.

1) Run the following SQL statement within SSMS:

   ```
   EXEC msdb.dbo.sp_grant_login_to_proxy @proxy_name=N'APPHelpDesk_SQLJobs', @login_name=N'ROOT\APPHelpDesk_SQLJobs'
   ```
The setup of the SQL Agent Job Proxy account is now complete.  SQL Server Management Studio can now be closed

[Top](SQL-Agent-Job-Proxy-Accounts)

---

## SQL Agent Proxy Use

The Proxy can then be used in jobs as described below:

### Associate Proxy with Job Steps

The proxy now needs to be associated with the required job steps.  This will ensure that steps in the jobs owned by that account run with a predictable and consistent security profile

The only exception to the Proxy authority is if a job step runs the _xp_cmdshell_ routine.  In this case the command run by _xp_cmdshell_ will use the _CmdExec_ proxy authorities

1) Either create a new SQL Agent job or edit an existing one

   Set the job owner to match the proxy you are going to use

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyGeneral.png|alt=Set Job Owner]]

2) Select the _Steps_ page

   Highlight the step to be configured and click _Edit_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyStep.png|alt=Add Job Proxy to Step]]

3) Set the _Run as_ field to the required proxy.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/SQLAgentJobProxyAccounts/JobProxyRunAs.png|alt=Run As]]

4) Repeat this process for all other job steps that need to be run using this proxy  

   Click _OK_ until the job is saved.

SQL Server Management Studio can now be closed

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [xp_cmdshell Proxy Account](xp_cmdshell-Proxy-Account) | [Top](SQL-Agent-Job-Proxy-Accounts) | [Change Proxy Account Password](Change-Proxy-Account-Password) Next |
--- | --- | ---