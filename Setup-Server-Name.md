| Previous [FineBuild Initialisation](FineBuild-Initialisation) | [Manual Install](#manual-setup-server-name-processing) | [Setup Service Timeout](Setup-Service-Timeout) Next |
--- | --- | ---

The name of the server must be in upper case.  This is because SQL Server has a history of problems occurring when the server name is not in upper case, particularly during the application of Service Packs and Cumulative Updates.

## FineBuild Setup Server Name Processing

Automated processing of Setup Server Name relates to Process Id *1BA* in the _FineBuild1Preparation_ script.  Automated processing of Upper case Server Name will always occurr if the server name is not in upper case.

The process used by the FineBuild script to change the server name is significantly different to the processing performed manually.

FineBuild uses a call to the _hostname.Rename_ API to change the server name.

If the server name is changed to upper case, then a reboot will be scheduled to allow the new name to be used.

[Top](Setup-Server-Name)

----
## Manual Setup Server Name Processing

The following steps show what you would have to do to setup Server Name manually.  FineBuild does all of this work for you automatically.

The user interface requires that the server is rebooted twice before proceeding further.

1) Right-click on _Computer_ and select _Properties_.

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/ServerPreparation/SetupServerName/ComputerProperties.png|alt=Computer Properties]]

2) If you are using Windows 2008 or above, click on _Advanced system settings_:

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/ServerPreparation/SetupServerName/AdvancedSettings.png|alt=Advanced Settings]]

3) Select the _Computer Name_ tab, and click on _Change_:

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/ServerPreparation/SetupServerName/SystemProperties.png|alt=System Properties]]

4) The user interface considers that a mixed case name and an upper case name are identical.  In order to force the server name to upper case the server must first be renamed, then named back to its original name but in upper case.

   Add a suffix to the server name.  In the example the letter _a_ has been used.  Click _OK_ to save the change.

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/ServerPreparation/SetupServerName/NewName.png|alt=New Name]]

5) Click _OK_ to acknowledge the need to reboot.

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/ServerPreparation/SetupServerName/RebootWarning.png|alt=Reboot Warning]]

6) Click _OK_ on all the preceeding windows until you get back to the Desktop.  Then click _Restart Now_ on the following message to reboot the computer:

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/ServerPreparation/SetupServerName/RebootNow.png|alt=Reboot Now]]

7) After the reboot, return to the _Computer Name_ tab and set the server back to its original name, but in upper case.  Click _OK_ to save the change, and then proceed with the reboot.

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/ServerPreparation/SetupServerName/UCName.png|alt=UC Name]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [FineBuild Initialisation](FineBuild-Initialisation) | [Top](Setup-Server-Name) | [Setup Service Timeout](Setup-Service-Timeout) Next |
--- | --- | ---