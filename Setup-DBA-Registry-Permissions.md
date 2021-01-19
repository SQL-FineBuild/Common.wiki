| Previous [Setup DBA File Permissions](Setup-DBA-File-Permissions) | [Manual Install](#manual-setup-dba-registry-permissions) | Setup WMI Permissions Next |
--- | --- | ---

FineBuild will Setup Registry Permissions for DBAs so they can access the SQL Server folders.

The Microsoft SQL Server install will set explicit registry security on the objects created during the install, overwriting any existing permissions.  The assigned permissions allow local Administrator access but do not allow access to the DBA groups.  FineBuild updates these permissions so that the DBA groups do have access, allowing DBA staff to perform their proper administrative functions on SQL Server.

Permissions need to be set up on the following registry keys:

*  HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Microsoft SQL Server
*  HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MSSQLServer
 
## FineBuild Setup Registry Permissions

FineBuild will automatically Setup Registry Permissions to allow DBAs to access the SQL Server registry keys.

The Setup Registry Permissions processing relates to Process Id **2CAI**. 

FineBuild also uses the following parameters to help Setup Registry Permissions:

| Parameter | Default Value | Description |
--- | --- | ---
| /GroupDBA: | _none_ | Name of DBA Windows group for _sysadmin_ access |
| /GroupDBANonSA: | _none_ | Name of DBA Windows group for low privilege access |

[Top](Setup-DBA-Registry-Permissions)

----

## Manual Setup DBA Registry Permissions

The following steps show what you would have to do to Setup Registry Permissions manually.  FineBuild does all of this work for you automatically.

The following process will allow DBA staff to access the specified SQL Server registry keys.  If you are using Windows 2003 and you did _not_ [Install Windows 2003 KB933789](Install-Windows-2003-KB933789), the registry permissions processing will be bypassed.

1) Open the Registry Editor by Start -> Run and type _regedit_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PostRequisites/SetupDBARegistryPermissions/Regedit Start.png|alt=Start RegEdit]]

2) Navigate to _HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Microsoft SQL Server_

   You will see a display similar to that below.  Right click on the registry key and select _Permissions_
 
   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PostRequisites/SetupDBARegistryPermissions/HKLMPermissions.png|alt=Set HKLM Permissions]]

3) Click on _Add_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PostRequisites/SetupDBARegistryPermissions/AddPermissions.png|alt=Add Permissions]]

4) Enter the DBA sysadmin group

   Click on _Check Names_ and then click on _OK_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PostRequisites/SetupDBARegistryPermissions/DBAGroup.png|alt=Specify DBA Group]]

5) Set the authorities to _Full Control_

   Click on _Apply_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PostRequisites/SetupDBARegistryPermissions/FullControl.png|alt=Full Permissions]]

6) Repeat steps 4) and 5), using the DBA Non-sysadmin group

   Set the authorities to _Read_ and click on _OK_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PostRequisites/SetupDBARegistryPermissions/Read.png|alt=Read Permissions]]

7) Repeat all the above process,

   Use the registry key _HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MSSQLServer_

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup DBA File Permissions](Setup-DBA-File-Permissions) | [Top](Setup-DBA-Registry-Permissions) | Setup WMI Permissions Next |
--- | --- | ---