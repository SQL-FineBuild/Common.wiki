| Previous [Configure SA Account](Configure-SA-Account) | [Manual Configuration](#manual-configure-xp_cmdshell-proxy-account) | [Configure Database Owner Account](Configure-Database-Owner-Account) Next |
--- | --- | ---

FineBuild can configure the _xp_cmdshell_ Proxy Account.

The _xp_cmdshell_ Proxy Account is not normally needed.  However, if there is a requirement for users _without_ Sysadmin authority to use _xp_cmdshell_ then a Proxy Account must be created.

## FineBuild Configure xp_cmdshell Proxy Account

The _xp_cmdshell_ Proxy Account configuration relates to Process Id **5CE** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupCmdshell: | No | No | N/A |
| SQL2017 | /SetupCmdshell: | No | No | N/A |
| SQL2016 | /SetupCmdshell: | No | No | N/A |
| SQL2014 | /SetupCmdshell: | No | No | N/A |
| SQL2012 | /SetupCmdshell: | No | No | N/A |
| SQL2008R2 | /SetupCmdshell: | No | No | N/A |
| SQL2008 | /SetupCmdshell: | No | No | N/A |
| SQL2005 | /SetupCmdshell: | No | No | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigCmdshell:_ can also be used.

FineBuild also uses the following parameters to help Configure _xp_cmdshell_ Proxy Account:

| Parameter | Default Value | Description |
--- | --- | ---
| /CmdShellAccount: | _none_ | Name of the _xp_cmdshell_ Proxy Account |
| /CmdShellPassword: | _none_ | Password for the _xp_cmdshell_ Proxy Account |

FineBuild will not by default configure the _xp_cmdshell_ Proxy Account, because most sites do not need this functionality.

If you want FineBuild to configure the _xp_cmdshell_ Proxy Account, then you must add the following parameter when you run FineBuild, and also supply the _CmdShellAccount_ and _CmdShellPassword_ parameters: 

   /SetupCmdshell:Yes

[Top](Configure-xp_cmdshell-Proxy-Account)

----

## Manual Configure xp_cmdshell Proxy Account

The following steps show what you would have to do for manual _xp_cmdshell_ Proxy Account configuration.  FineBuild does all of this work for you automatically.

To configure the XP_Cmdshell Proxy Account, follow the procedure given in [xp_cmdshell Proxy Account](xp_cmdshell-Proxy-Account).
 
[Top](Configure-xp_cmdshell-Proxy-Account)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure SA Account](Configure-SA-Account) | [Top](Configure-xp_cmdshell-Proxy-Account) | [Configure Database Owner Account](Configure-Database-Owner-Account) Next |
--- | --- | ---