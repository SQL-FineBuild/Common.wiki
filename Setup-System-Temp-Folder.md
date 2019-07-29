| [Setup SQL Folder Structure](Setup-SQL-Folder-Structure) | [Manual Install](#manual-setup-system-temp-folder-processing) | [Setup All Users Temp Folder](Setup-All-Users-Temp-Folder) Next |
--- | --- | ---

FineBuild can set the location of the Windows _\Temp_ folder so that it is more accessible when needed for troubleshooting.

The same _\Temp_ folder will be used for all user temporary files, so there is a single place to look for and manage these files.

## FineBuild System Temp Folder Processing

Processing of System Temp Folder relates to Process Id **1GE** in the _FineBuild1Preparation_ script.  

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

[Top](Setup-System-Temp-Folder)

----

## Manual Setup System Temp Folder Processing

The following steps show what you would have to do to setup System Temp Folder manually.  FineBuild does all of this work for you automatically.

1) Ensure the system Temp folder is placed on the _/DrvTemp:_ drive (eg /DrvTemp:T)

   Create the folder T:\Temp if it does not already exist

2) Check if the environment variables have been set to use T:\Temp

   If they are not pointing to T:\Temp then change them using the process below.  All accounts that are associated with SQL Server batch jobs should be set to use the system Temp folder, as the SQL Server service account expects to find certain files in this location

3) Right-click on the _Computer_ icon and select _Properties_

   Click on the _Advanced_ tab then click on the _Environment Variables_ button.  Check the _User variables_ section

   If _TEMP_ and _TMP_ are not pointing to T:\Temp, select each variable in turn and click on _Edit_.  Change the value of the variable to T:\Temp as shown.  Click _OK_ to save the new settings

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/FolderPreparation/SetupSystemTempFolder/SetTemp.png|alt=Set Temp Folder]]

4) Scroll down in the _System variables_ section

   If _TEMP_ and _TMP_ are not pointing to T:\Temp, select each variable in turn and click on _Edit_.  Change the value of the variable to T:\Temp as shown.  Click _OK_ to save the new settings.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/FolderPreparation/SetupSystemTempFolder/SetSystemTemp.png|alt=Set System Temp Folder]]

5) The final setup for these variables is shown below

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/FolderPreparation/SetupSystemTempFolder/Final.png|alt=Final]]

[Top](Setup-System-Temp-Folder)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup SQL Folder Structure](Setup-SQL-Folder-Structure) | [Top](Setup-System-Temp-Folder) | [Setup All Users Temp Folder](Setup-All-Users-Temp-Folder) Next |
--- | --- | ---