| Previous [SQL Agent Job Proxy Accounts](SQL-Agent-Job-Proxy-Accounts) | [Connection String Stability](Connection-String-Stability) Next |
--- | ---

It is important to synchronise the changing of a proxy account password in both Windows and SQL Server, otherwise SQL Server will use the old password value and the account may be locked out.

To change the password in SQL Server for a proxy, the details for the Credential are updated.

1) Start SQL Server Management Studio.
 
   Connect to the instance using Object Explorer, and then navigate to Credentials.  Right-click on the credential (e.g. _##xp_cmdshell_proxy_account##_) and select _Properties_.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/ChangeProxyPassword/ProxyCredentialsProperties.png|alt=Proxy Credentials Properties]]

2) Enter the new password and click _OK_.  Save the new password to the [DBA Password Store](DBA-Password-Store).

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/BestPractice/SQLProxyAccounts/ChangeProxyPassword/ProxyCredentialsPassword.png|alt=Proxy Credentials Password]]

SQL Server Management Studio can now be closed.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [SQL Agent Job Proxy Accounts](SQL-Agent-Job-Proxy-Accounts) | [Top](Change-Proxy-Account-Password) | [Connection String Stability](Connection-String-Stability) Next |
--- | --- | ---