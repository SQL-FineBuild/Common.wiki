| Previous [Large Scale Deployment Using SQL FineBuild](Large-Scale-Deployment-Using-SQL-FineBuild) | [Workhorse Server Role](Workhorse-Server-Role) Next |
--- | ---

This page describes the Site Level SQL FineBuild deployment file.

The assumptions relating to this role are:

* A separate Defaults file will be created for each of the Production, Test, and Development environments
* A DNS Vanity Name will be used to identify the Mail Server for the Database Mail configuration
* A Management Server will be defined to host MDS, MDW, Distributed Replay Controller, etc.

1) Create a file in the [Site SQL Files Folder](Site-SQL-Files-Folder) similar to the example below.  Call the file _SQLProd.bat_ and use accounts and server names used by your organisation.

   * The site defaults file enforces the use of the DBA Sysadmin and Non-sysadmin groups for all FineBuild SQL installations
   * It identifies the site email server
   * It identifies a specific server to be used to host the Master component of Master/Target facilities within SQL Server
   * It idetifies accounts that will be used in all Production builds
   * All servers that are built using these parameters will by default install SQL Server 2016.  If you want to use a different default version of SQL Server, then change the value of the _SQLVERSION_ variable
   * At execution time navigate to the [Site SQL Files Folder](Site-SQL-Files-Folder) and run the install process from there.  The ```CALL "..\%SQLVERSION%\``` syntax will then run the FineBuild process for the required version of SQL Server
```
  REM Copyright FineBuild Team © 2014 - 2016.  Distributed under Ms-Pl License
  REM
  IF '%SQLVERSION%' == '' SET SQLVERSION=SQL2016
  CALL "..\%SQLVERSION%\FineBuild\SQLFineBuild.bat" %*             ^
   /IAcceptLicenseTerms                                            ^
   /GroupDBA:"GBGGDBAS01"        /GroupDBANonSA:"GBGGDBAN01"       ^
   /MailServer:"Acme.Mail.Prod.fs"                                 ^
   /ManagementServer:"PDGB01SQLS0010"                              ^
   /MDWAccount:"ROOT\AppGB_SQLMDW_0001" /MDWPassword:"Q5vnf3h$ym*mnrHJdgLc"
```
2) Create similar files called _SQLTest.bat_ and _SQLDev.bat_ for use with those environments.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Large Scale Deployment Using SQL FineBuild](Large-Scale-Deployment-Using-SQL-FineBuild) | [Top](Site-Level-Default-Values) | [Workhorse Server Role](Workhorse-Server-Role) Next |
--- | --- | ---