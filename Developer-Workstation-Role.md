| Previous [Management Server Role](Management-Server-Role) | [Administration Server Role](Administration-Server-Role) Next |
--- | ---

This page describes the Developer Workstation Role SQL FineBuild deployment file.

The assumptions relating to this role are:

* Each developer has their own personal workstation
* SQL Server is one of many software components that will be installed, so SQL memory must be limited to 800MB
* All software will be installed on the System drive
* The default SQL Server account names will be used for all services

1. Create a role file in the [Site SQL Files Folder](Site-SQL-Files-Folder) similar to the example below.  Call the file _SQLWorkstation.bat_.

   The role file contains all the parameters that define the role.
```
  REM Copyright FineBuild Team © 2014 - 2016.  Distributed under Ms-Pl License
  REM
  CALL "SQLDev.bat" %*           /Type:Workstation             ^
   /IAcceptLicenseTerms          /Edition:Dev                  ^
   /SAPWD:"UseAL0ngPa55phrase!"  /spConfigureMaxServerMemory:800
```
2. In this example, it is not necessary to create an install file for each server, as there are no server-specific items.  

3. When the _SQLWorkstation_ file is run, it runs the environment default values file which in turn invokes FineBuild with the combined set of parameters.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Management Server Role](Management-Server-Role) | [Top](Developer-Workstation-Role) | [Administration Server Role](Administration-Server-Role) Next |
--- | --- | ---