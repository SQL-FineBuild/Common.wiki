| Previous [SQL Server Proxy Accounts](SQL-Server-Proxy-Accounts) | [SQL Agent Job Proxy Accounts](SQL-Agent-Job-Proxy-Accounts) Next |
--- | ---

The xp_cmdshell proxy is required to allow users _without_ sysadmin rights to use the _xp_cmdshell_ routine.  The xp_cmdshell proxy account provides a set of Windows authorities that are used by xp_cmdshell in this situation.  

If a user who has sysadmin authority uses xp_cmdshell, the Windows authorities granted to the SQL Server service account are used.

If an xp_cmdshell proxy has not been defined, then any use of xp_cmdshell by a user without sysadmin rights fails.  This includes use of xp_cmdshell within SQL Agent jobs run using a SQL Agent job proxy.  Even after the xp_cmdshell proxy has been defined, users must be granted _Execute_ rights on xp_cmdshell before they can use it.

It is important that an account with low privileges is used for the xp_cmdshell proxy.  If an account with high privileges is used, it is possible for a skilled user to exploit the xp_cmdshell proxy account authorities to grant equivalent authorities to another account.  **Never give the xp_cmdshell proxy account Windows local Administrator authority or SQL Server sysadmin authority.**

The xp_cmdshell proxy account must be given read/execute rights on _CMD.EXE_ in the _Windows\System32_ folder.  Preferably this should be done using a GPO.

The following process will configure the xp_cmdshell proxy.

1) Create the xp_cmdshell Windows account.

   Follow your site standards to get the proxy account created.  Typically, the process takes about 2 days to complete, and often is requested via an email such as the example below.

   The supplied password should immediately be changed and recorded in the [DBA Password Store](DBA-Password-Store).  The password must comply with site security policy standards, and it is recommended that the password is at least 20 characters long and contains multiple examples of upper case, lower case, numeric and special characters.

   (In SQL Server 2000, only the first 15 characters of the password for a proxy are stored and used.  This restriction has been removed for SQL Server 2005 and above.)

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/xp_cmdshellProxyAccount/AccountCreateTicket.png|alt=Create Ticket]]

2) Start SQL Server Management Studio (Start -> Programs -> Microsoft SQL Server -> SQL Server Management Studio).  Connect to the instance using Object Explorer, then right-click on the Server and select _Properties_.

   The remaining processing in this section can also be performed by the _sp_xp_cmdshell_proxy_account_ stored procedure.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/xp_cmdshellProxyAccount/SSMSInstanceProperties.png|alt=SSMS Instance Properties]]

3) Select the _Security_ page.  Check _Enable server proxy account_ and click on the ellipses button by the _Proxy account_ field.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/xp_cmdshellProxyAccount/CmdShellProxyEnable.png|alt=CmdShell Proxy Enable]]

4) Set the Location to the domain, enter the proxy account name as specified on the work request, and then click _OK_.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/xp_cmdshellProxyAccount/CmdShellAccountSelect.png|alt=CmdShell Account Select]]

5) Enter the password for the proxy account, and then click _OK_.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/xp_cmdshellProxyAccount/CmdShellProxyPassword.png|alt=CmdShell Proxy Password]]

6) A credential called _##xp_cmdshell_proxy_account##_ is automatically created.  Management Studio can now be closed.  

   Any non-sysadmin user that needs to use xp_cmdshell must be granted _EXECUTE_ rights on xp_cmdshell.

If the password for a proxy needs to be changed, see [Change a Proxy Account Password](Change-a-Proxy-Account-Password).

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [SQL Server Proxy Accounts](SQL-Server-Proxy-Accounts) | [Top](xp_cmdshell-Proxy-Account) | [SQL Agent Job Proxy Accounts](SQL-Agent-Job-Proxy-Accounts) Next |
--- | --- | ---