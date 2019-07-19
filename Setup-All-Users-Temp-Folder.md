| [Setup System Temp Folder](Setup-System-Temp-Folder) | [Manual Install](#manual-setup-all-users-temp-folder-processing) | [Setup Folder Permissions](Setup-Folder-Permissions) Next |
--- | --- | ---

FineBuild can set the location of the Windows _\Temp_ folder for all users, so that that temporary files are more accessible when needed for troubleshooting.

The folder location used in [Setup System Temp Folder](Setup-System-Temp-Folder) is applied to all user accounts.  This can only be done by updating the registry using _Regedit_.

## FineBuild All Users Temp Folder Processing

Processing of All Users Temp Folder relates to Process Id **1GF** in the _FineBuild1Preparation_ script.

This processing is controlled by the following parameter:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupTempWin: | Yes | Yes | Yes |
| SQL2017 | /SetupTempWin: | Yes | Yes | Yes |
| SQL2016 | /SetupTempWin: | Yes | Yes | Yes |
| SQL2014 | /SetupTempWin: | Yes | Yes | Yes |
| SQL2012 | /SetupTempWin: | Yes | Yes | Yes |
| SQL2008R2 | /SetupTempWin: | Yes | Yes | Yes |
| SQL2008 | /SetupTempWin: | Yes | Yes | Yes |
| SQL2005 | /SetupTempWin: | Yes | Yes | Yes |

FineBuild uses the following parameter to help setup the System Temp folder:

| Parameter | Default Value | Description |
--- | --- | ---
| /DrvTempWin: | C | Drive location for System Temp folder |

[Top](Setup-All-Users-Temp-Folder)

----
## Manual Setup All Users Temp Folder Processing

The following steps show what you would have to do to setup All Users Temp Folder manually.  FineBuild does all of this work for you automatically.

The settings for system _\Temp_ folder location are applied to user accounts.  

1) Open the Registry Editor by Start -> Run and type _regedit_

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/FolderPreparation/SetupAllUsersTempFolder/RegeditCmd.png|alt=Regedit Command]]

2) Navigate to {"HKEY_USERS"}.  You will see a display similar to that below:

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/FolderPreparation/SetupAllUsersTempFolder/HKCU.png|alt=HKCU]]

3) For every entry under _{"HKEY_USERS"}_ that does **not** end with the string _{"_Classes"}_, perform the following processing:

   Navigate to the _Environment_ subkey, and set the value of _TEMP_ and _TMP_ to the system \Temp folder (eg _T:\Temp_).

   [[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/FolderPreparation/SetupAllUsersTempFolder/SetTemp.png|alt=Set Temp Location]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup System Temp Folder](Setup-System-Temp-Folder) | [Top](Setup-All-Users-Temp-Folder) | [Setup Folder Permissions](Setup-Folder-Permissions) Next |
--- | --- | ---