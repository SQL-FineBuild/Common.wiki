| Previous [Install Taskpad View Report](Install-Taskpad-View-Report) | [Manual Install](#manual-rs-scripter-install) | [Install Linked Report Generator](Install-Linked-Report-Generator) Next |
--- | --- | ---

FineBuild can install and configure Reporting Services Scripter (RS Scripter) as part of the SQL Server install process.  If you do not want to include RS Scripter in your FineBuild install, then do not download it.

**RS Scripter** was written by Jasper Smith, a SQL Server MVP.  It was chosen to be included in FineBuild because it enables scripting of Microsoft SQL Server Reporting Services catalog items to aid in transferring them from one server to another. 

RS Scripter works with all SSRS components up to SQL Server 2008, but does not process Report Parts or any other components introduced from SQL Server 2008 R2 onwards.  The original web site that hosted RS Scripter is no longer available and a copy captured by Web Archive is used below.

| Item | Location |
--- | ---
| RS Scripter archived home page | https://web.archive.org/web/20120830141644/http://www.sqldbatips.com/showarticle.asp?ID=62 |
| RS Scripter archived download | https://web.archive.org/web/20120830141644/http://www.sqldbatips.com/samples/code/RSScripter/RSScripter.zip |
| RS Scripter archived documentation | https://web.archive.org/web/20120220094708/http://www.sqldbatips.com/samples/code/RSScripter/readme.htm |
| RS Scripter introduction | https://siddhumehta.blogspot.com/2009/10/how-to-automate-ssrs-reports-deployment.html |
| RS Scripter report deployment | https://ranimsbi.blogspot.com/2010/12/using-rs-scripter-to-create-deployment.html |

## FineBuild RS Scripter Install

Automated silent installation of RS Scripter is performed by Process Id **4RC** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupRSScripter: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstRSScripter:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install RS Scripter:

| Prameter |  Default Value | Description |
--- | --- | ---
| /RSScripterZip: | RSScripter.zip | Name of file holding RS Scripter install media |

RS Scripter will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.

If you want to install it with a _FULL_ build, the following parameter should be added at run time:

   _/SetupSQLTools:Yes_

RS Scripter cannot be installed by FineBuild on a Windows Core operating system because it is supplied in zip file format.

The FineBuild install for RS Scripter includes the following:

* [Perform a RS Scripter install](#install-rs-scripter)
* [Setup Menu Item](#setup-menu-item)

[Top](Install-Reporting-Services-Scripter)

----

## Manual RS Scripter Install

The following steps show what you would have to do to install RS Scripter manually.  FineBuild does all of this work for you automatically.

### Install RS Scripter

1) Navigate to the _Additional Components_ folder

   Right-click on _RSScripter.zip_ and select _Extract All_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/ReportServicesScripter/RS Scripter Explorer.png|alt=Explorer]]

2) Extract all files to _C:\Program Files\RS Scripter_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/ReportServicesScripter/RS Scripter Extract.png|alt=Extract]]

### Setup Menu Item

1) Navigate to _C:\Program Files\RS Scripter_

   Right-click on _RSScripter.exe_ and select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/ReportServicesScripter/RS Scripter Shortcut Copy.png|alt=Copy Shortcut]]

2) Navigate to the SQL Server Reporting Services menu folder on 2)

   Select _Paste Shortcut_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/ReportServicesScripter/RS Scripter Shortcut Paste.png|alt=Paste Shortcut]]

3) Right-click on the menu shortcut

   Rename it to _RS Scripter_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/ReportServicesScripter/RS Scripter Shortcut Rename.png|alt=Rename Shortcut]]

[Top](Install-Reporting-Services-Scripter)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Taskpad View Report](Install-Taskpad-View-Report) | [Top](Install-Reporting-Services-Scripter) | [Install Linked Report Generator](Install-Linked-Report-Generator) Next |
--- | --- | ---