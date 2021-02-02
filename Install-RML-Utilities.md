| Previous [Install Process Monitor](Install-Process-Monitor) | [Manual Install](#manual-rml-utilities-install) | [Install SQL Nexus](Install-SQL-Nexus) Next |
--- | --- | ---

FineBuild can install and configure the Replay Markup Language (RML) Utilities as part of the SQL Server install process.  If you do not want to include RML Utilities in your FineBuild install, then do not download it.

**RML Utilities** is written by Microsoft.  It was chosen to be included in FineBuild because it is an important SQL Support Team tool for providing analysis of SQL Server dump information.

RML Utilities is supported up to SQL Server 2014.  However, for SQL Server 2012 and above you should [Setup Distributed Replay](Setup-Distributed-Replay).

If you install the RML Utilities, you must also [Install Report Viewer](Install-Report-Viewer) component.

| Item | Location |
--- | ---
| RML Utilities home page | https://support.microsoft.com/kb/944837 |
| RML Utilities download x86 | The x86 download for RML utilities is no longer available |
| RML Utilities download x64 | https://www.microsoft.com/en-gb/download/details.aspx?id=4511 |
| RML Utilities introduction | https://www.sqlservercentral.com/blogs/replaying-workloads-with-the-rml-utilities |

## FineBuild RML Utilities Install

Automated silent installation of RML Utilities is performed by Process Id **4TF** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupRMLTools: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupRMLTools: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupRMLTools: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupRMLTools: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupRMLTools: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupRMLTools: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupRMLTools: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupRMLTools: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstRMLTools:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install RML Utilities:

| Parameter | Platform | Default Value | Description |
--- | --- | --- | ---
| /RMLToolsX86msi: | 32-bit | RMLSetup_X86.msi | Name of RML Utilities install file |
| /RMLToolsX64msi: | 64-bit | RMLSetup_AMD64.msi | Name of RML Utilities install file |

RML Utilities will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
  /SetupSQLTools:Yes
```
The FineBuild install for RML Utilities includes the following:

* [Install RML Utilities](#install-rml-utilities)
* [Setup Menu Item](#setup-menu-item)

[Top](Install-RML-Utilities)

----

## Manual RML Utilities Install
The following steps show what you would have to do to install RML Utilities manually.  FineBuild does all of this work for you automatically.

### Install RML Utilities

1) Navigate to the _Additional Components_ folder

   Double-click on the relevant install file

   | OS Type | File |
   --- | ---
   | 32-bit | RMLSetup_X86.msi |
   | 64-bit | RMLSetup_AMD64.msi |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities Explorer.png|alt=Explorer]]

2) The Welcome window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities Welcome.png|alt=Welcome]] 

3) Accept the License Agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities License.png|alt=License]]

4) Accept the installation Folder location

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities Location.png|alt=Install Location]]

5) Setup is now ready to install

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities Ready.png|alt=Ready to Install]]

6) The installation has completed successfully

   Click _Close_ to end

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities Complete.png|alt=Complete]]

### Setup Menu Item

Move the menu for _RML Utilities_ for SQL Server to the _Microsoft SQL Server_ menu structure, so that all tools for SQL Server are found in one place.

1) Navigate to Start -> All programs

   Right-click on _RML Utilities for SQL Server_ and select _Explore_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities Menu Explorer.png|alt=Menu Explore]]

2) Drag the _RML Utilities for SQL Server_ folder to the _Microsoft SQL Server\Configuration Tools_ folder

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/RMLUtilities/RML Utilities Menu Drag.png|alt=Menu Drag]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Process Monitor](Install-Process-Monitor) | [Top](Install-RML-Utilities) | [Install SQL Nexus](Install-SQL-Nexus) Next |
--- | --- | ---