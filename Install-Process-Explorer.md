| Previous [Install PDF Reader](Install-PDF-Reader) | [Manual Install](#manual-process-explorer-install) | [Install Process Monitor](Install-Process-Monitor) Next |
--- | --- | ---

FineBuild can install and configure Process Explorer as part of the SQL Server install process.

**Process Explorer** was originally produced by Sysinternals, now part of Microsoft.  It can be considered as an advanced version of Windows Task Manager, and was chosen to be included in FineBuild to help troubleshoot failures in SQL Server components, SSIS packages, etc.

| Item | Link |
--- | ---
| Process Explorer home page | https://technet.microsoft.com/en-us/sysinternals/bb896653.aspx |
| Process Explorer download | https://download.sysinternals.com/files/ProcessExplorer.zip |
| Process Explorer tutorial | https://www.howtogeek.com/school/sysinternals-pro/lesson2/ |

## FineBuild Process Explorer Install

Automated silent installation of Process Explorer is performed by Process Id **4TD** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupProcExp: | Yes | Yes | Yes |
| SQL2017 | /SetupProcExp: | Yes | Yes | Yes |
| SQL2016 | /SetupProcExp: | Yes | Yes | Yes |
| SQL2014 | /SetupProcExp: | Yes | Yes | Yes |
| SQL2012 | /SetupProcExp: | Yes | Yes | Yes |
| SQL2008R2 | /SetupProcExp: | Yes | Yes | Yes |
| SQL2008 | /SetupProcExp: | Yes | Yes | Yes |
| SQL2005 | /SetupProcExp: | Yes | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/InstProcExp:_ can also be used.

FineBuild also uses the following parameters to help install Process Explorer:

| Parameter | Default Value | Description |
--- | --- | ---
| /ProcExpDir: | ProcessExplorer | Name of folder to hold Process Explorer program |
| /ProcExpexe: | procexp.exe | Name of Process Explorer program file |
| /ProcExpZip: | ProcessExplorer.zip | Name of file holding Process Explorer install media |

Process Explorer cannot be installed by FineBuild on a Windows Core operating system because it is supplied in zip file format.

The FineBuild install for Process Explorer includes the following:

* Perform a [Process Explorer install](#process-explorer-install)
* [Setup Process Explorer Menu Item](#setup-process-explorer-menu-item)

[Top](Install-Process-Explorer)

----

## Manual Process Explorer Install

The following steps show what you would have to do to install Process Explorer manually.  FineBuild does all of this work for you automatically.

### Process Explorer Install

1) Navigate to _C:\Program Files_

   Create a subfolder _ProcessExplorer_

2) Navigate to the _Additional Components_ folder

   Double-click on _ProcessExplorer.zip_.  Highlight all files, right-click and select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/InstallProcessExplorer/Copy.png|alt=Copy]]

3) Paste the Process Explorer files into _C:\Program Files\ProcessExplorer_

### Setup Process Explorer Menu Item

This procesdure will set up a menu item for Process Explorer in the _Administrative Tools_ menu.

1) Right-click on _procexp.exe_

   Select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/InstallProcessExplorer/MenuCopy.png|alt=Copy Menu]]

2) Open the All Users _Administrative Tools_ menu folder

   Click on _Start_, right-click on _Administrative Tools_ and select _Open_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/InstallProcessExplorer/MenuNavigate.png|alt=Navigate]]
 
3) Right-click within the Administrative Tools folder

   Next, right-click and select _Paste Shortcut_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/InstallProcessExplorer/MenuPaste.png|alt=Menu Paste]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install PDF Reader](Install-PDF-Reader) | [Top](Install-Process-Explorer) | [Install Process Monitor](Install-Process-Monitor) Next |
--- | --- | ---