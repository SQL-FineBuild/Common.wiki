| Previous [Install Reporting Services Scripter](Install-Reporting-Services-Scripter) | [Manual Install](#manual-linked-report-generator-install) | [Install SQL Best Practice Analyzer](Install-SQL-Best-Practice-Analyzer) Next |
--- | --- | ---

FineBuild can install and configure Linked Report Generator (RSLinkGen) as part of the SQL Server install process.  If you do not want to include Linked Report Generator in your FineBuild install, then do not download it.

**Linked Report Generator** is written by Jasper Smith, a former SQL Server MVP.  It was chosen to be included in FineBuild because it enables automatic generation of linked reports to any number of Reporting Services folders based on a single base report.

The original web site that hosted Linked Report Generator is no longer available and a copy captured by Web Archive is used below.

| Item | Location |
--- | ---
| Linked Report Generator archived home page | https://web.archive.org/web/20120227135656/http://www.sqldbatips.com/showarticle.asp?ID=73 |
| Linked Report Generator archived download | https://web.archive.org/web/20120227135656/http://www.sqldbatips.com/samples/code/RSLinkgen/RSLinkgen.zip |
| Linked Report Generator archived documentation | https://web.archive.org/web/20111011131018/http://sqldbatips.com/samples/code/RSLinkgen/readme.htm |

## FineBuild Linked Report Generator Install

Automated silent installation of Linked Report Generator is performed by Process Id **4RD** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupRSLinkGen: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstRSLinkGen:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install Linked Report Generator:

| Parameter |  Default Value | Description |
--- | --- | ---
| /RSLinkGenZip: | RSLinkGen.zip | Name of file holding Linked Report Generator install media |

Linked Report Generator will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
  /SetupSQLTools:Yes
```
Linked Report Generator cannot be installed by FineBuild on a Windows Core operating system because it is supplied in zip file format.

The FineBuild install for Linked Report Generator includes the following:

* [Install Linked Report Generator](#install-linked-report-generator)
* [Setup Menu Item](#setup-menu-item)

----

## Manual Linked Report Generator Install

The following steps show what you would have to do to install Linked Report Generator manually.  FineBuild does all of this work for you automatically.

### Install Linked Report Generator

1) Navigate to the _Additional Components_ folder

   Right-click on _RSLinkgen.zip_ and select _Extract All_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/LinkedReportGenerator/RSLinkGen Explorer.png|alt=Explorer]]

2) Extract all files to _C:\Program Files\RSLinkgen_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/LinkedReportGenerator/RSLinkGen Extract.png|alt=Extract Files]]

### Setup Menu Item

This section adds an entry for Linked Report Generator to the Report Services menu

1) Navigate to _C:\Program Files\Linked Report Generator_

   Right-click on _RSLinkgen.exe_ and select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/LinkedReportGenerator/RSLinkGen Menu Copy.png|alt=Copy Menu]]

2) Navigate to the SQL Server Reporting Services menu folder on C:\

   Select _Paste Shortcut_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/LinkedReportGenerator/RSLinkGen Menu Paste.png|alt=Paste Menu]]

3) Right-click on the menu shortcut

   Rename it to _Linked Report Generator_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/LinkedReportGenerator/RSLinkGen Shortcut Rename.png|alt=Rename Menu]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Reporting Services Scripter](Install-Reporting-Services-Scripter) | [Top](Install-Linked-Report-Generator) | [Install SQL Best Practice Analyzer](Install-SQL-Best-Practice-Analyzer) Next |
--- | --- | ---