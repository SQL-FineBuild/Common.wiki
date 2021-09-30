| Previous [Build Scripts Folder Contents](Build-Scripts-Folder-Contents) | [Add New SQL Windows Version](Add-New-SQL-Windows-Version) Next |
--- | ---

This section details the steps needed to add a new SQL Server Version to SQL FineBuild. 
 
The details shown take the form of a worked example for the addition of SQL Server 2022 to SQL FineBuild.  A similar process can be used to further upgrade SQL FineBuild when the version following SQL 2022 is releases.

This process consists of the following steps:

* [Setup SQL Version Folder](#setup-sql-version-folder)
* [Configuration File Changes](#configuration-file-changes)
* [FBConfigBuild Changes](#fbconfigbuild-changes)
* [Exploiting New SQL Server Features](#exploiting-new-sql-server-features)

[Top](Add-New-SQL-Server-Version)

---

## Setup SQL Version Folder

A folder must be set up to hold the SQL FineBuild and Microsoft install media for the new SQL Server version.

1) Copy the high-level folder for the most recent version of SQL Server

   Give it the name of the new SQL Server version.

   For example, copy the SQL FineBuild SQL2019 folder and call it SQL2022.  The folder for the most recent version should be used as there will be fewer changes needed to support the new SQL Server version

   **screenshot to be added**

2) Delete files relating to the old SQL Server version install media

   Navigate to the new folder and delete all the sub-folders for the previous SQL Server version

   Navigate to the _\Service Packs\RTM _ sub-folder of the new folder and delete all files

3) Prepare the _Config.xml_ file for the new SQL Version

   Navigate to the new _\FineBuild_ folder

   Rename the _Config.xml_ file to match the new version of SQL Server

   For example, rename _SQL2019Config.xml_ to _SQL2022Config.xml_

   **screenshot to be added**

[Top](Add-New-SQL-Server-Version)

---

## Configuration File Changes

The FineBuild Configuration File must be changed for the new SQL Server version.  Edit the _Config.xml_ file using a text editor such as NotePad.

1) Set High-Level Config Key

   Change the _<Config>_ key to match the new version of SQL Server

   For example, change _<SQL2019Config>_ to _<SQL2022Config>_

2) _<Global_ key changes

   Only one or two changes are normally needed for attributes held under the _<Global_ key

   * Set Service Pack level

     If a beta release of the new SQL Server version is being used, set the _SPLevel_ attribute to the relevant pre-release version

     For example, change the value of _SPLevel_ from "RTM" to "CTP1", and also create a sub-folder of the _\Service Packs_ folder also called _CTP1_

     The _SPLevel_ attribute should be changed to "RTM" when the new SQL Server version is formally released

   * Set Cumulative Update level

     The value of the _SPCULevel_ key should be set to "CU1"

     The value of the _SPCULevel_ key should be changed to match the latest CU number as Cumulative Updates are released

3) _<Strings_ key changes

   A number of changes and additions will be needed for attributes held under the _<Strings_ key:

   * Add new SQL Menu item

     Duplicate the menu item for the most recent version of SQL Server

     Change the attribute name for the menu item to match the new version of SQL Server

     Update the menu text to match the name used by the new version of SQL Server

   * CLSid Attribute changes

     Some of the CLSId attributes will need to be reviewed and changed where necessary:
     ```
     CLSIdDRUCtlr CLSIdDTExec CLSIdSQL CLSIdSQLSetup CLSIdSSIS
     ```
     It can be difficult to find the new values.  The best way is to install the new version of SQL Server then use the DCOM Component snap-in for the Management Console to find the new CLSId values

   * Report Service attribute changes

     The values for the following Report Service attributes will need to be reviewed and changed where necessary:
     ```
     RsFxVersion RSVersionNum ReportViewerVersion
     ```
   * SSIS Attribute changes

     The values for the following SSIS attributes will need to be reviewed and changed where necessary:
     ```
     InstIS InstISMaster InstISWorker
     ```
     For example, change the value for the _InstIS_ attribute from "MSDtsServer150" to "MSDtsServer160"

   * SQL Server Attribute changes

     The values for the following will will need to be reviewed and changed where necessary:
     ```
     NativeOS SQLVersionNet SQLVersionNum SQLVersionWMI VSVersionNum VSVersionPath
     ```
     For example, change the value for the _SQLVersionNum_ attribute from "150" to "160"

4) _<Files_ key changes

   A number of attributes held under the _<Files_ key need to be removed.

   Remove all attributes and their values that are used to define Cumulative Updates.  These will be in the form:
   ```
   RTMX64CU1 RTMX64CU2 etc
   ```
   These attributes will need to be added back into the Configuration file along with the values for the new CU files as Cumulative Updates are released for the new SQL Server version

[Top](Add-New-SQL-Server-Version)

---

## FBConfigBuild Changes

To be completed


[Top](Add-New-SQL-Server-Version)

---

## Exploiting New SQL Server Features

To be completed

[Top](Add-New-SQL-Server-Version)

---

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Build Scripts Folder Contents](Build-Scripts-Folder-Contents) | [Top](Add-New-SQL-Server-Version) | [Add New SQL Windows Version](Add-New-SQL-Windows-Version) Next |
--- | --- | ---