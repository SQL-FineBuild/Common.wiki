| Previous [Configure Integration Services Instance](Configure-Integration-Services-Instance) | [Configure Standard Accounts](Configure-Standard-Accounts) Next |
--- | ---

No configuration of the Notification Services Instance is performed by FineBuild.

Notification Services should not be installed unless it is used for legacy applications.  Where Event Processing is required, it is recommended to [Install StreamInsight](Install-StreamInsight).

FineBuild uses the following parameter to control the _installation_ of Notification Services:

| Parameter | Edition | Value |
--- | --- | ---
| /SetupSQLNS: | any except below | Yes |
| /SetupSQLNS: | Web | N/A |
| /SetupSQLNS: | Workgroup | N/A |
| /SetupSQLNS: | Express | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/InstSQLNS:_ can also be used.

Notification Services cannot be installed on Windows 2012 or above.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure Integration Services Instance](Configure-Integration-Services-Instance) | [Top](Configure-Notification-Services-Instance) | [Configure Standard Accounts](Configure-Standard-Accounts) Next |
--- | --- | ---