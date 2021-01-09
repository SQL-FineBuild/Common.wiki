| Previous [Install Process Explorer](Install-Process-Explorer) | [Manual Install](#manual-process-monitor-install) | [Install RML Utilities](Install-RML-Utilities) Next |
--- | --- | ---

FineBuild can install and configure Process Monitor as part of the SQL Server install process.

**Process Monitor** was originally produced by Sysinternals, now part of Microsoft.  It is an advanced tool that shows real-time file system, registry and thread activity.  It is often vital in troubleshooting problems within executable code.

| Item | Location |
--- | ---
| Process Monitor home page | https://technet.microsoft.com/en-us/sysinternals/bb896645 |
| Process Monitor download | https://download.sysinternals.com/files/ProcessMonitor.zip |
| Process Monitor tutorial | https://www.howtogeek.com/school/sysinternals-pro/lesson4/ |
| Process Monitor video | https://www.youtube.com/watch?v=SH_JqB_XwWg |

## FineBuild Process Monitor Install

Automated silent installation of Process Monitor is performed by Process Id **4TE** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupProcMon: | Yes | Yes | Yes |
| SQL2017 | /SetupProcMon: | Yes | Yes | Yes |
| SQL2016 | /SetupProcMon: | Yes | Yes | Yes |
| SQL2014 | /SetupProcMon: | Yes | Yes | Yes |
| SQL2012 | /SetupProcMon: | Yes | Yes | Yes |
| SQL2008R2 | /SetupProcMon: | Yes | Yes | Yes |
| SQL2008 | /SetupProcMon: | Yes | Yes | Yes |
| SQL2005 | /SetupProcMon: | Yes | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/InstProcMon:_ can also be used.

FineBuild also uses the following parameters to help install Process Monitor:

| Parameter | Default Value | Description |
--- | --- | ---
| /ProcMonDir: | ProcessMonitor | Name of folder to hold Process Monitor program |
| /ProcMonexe: | procmon.exe | Name of Process Monitor program file |
| /ProcMonZip: | ProcessMonitor.zip | Name of file holding Process Monitor install media |

Process Monitor cannot be installed by FineBuild on a Windows Core operating system because it is supplied in zip file format.

The FineBuild install for Process Monitor includes the following:

* Perform a [Process Monitor Install](#process-monitor-install)
* [Setup Process Monitor Menu Item](#setup-process-monitor-menu-item)

[Top](Install-Process-Monitor)

----

## Manual Process Monitor Install

The following steps show what you would have to do to install Process Monitor manually.  FineBuild does all of this work for you automatically.

### Process Monitor Install

1) Navigate to _C:\Program Files_

   Create a subfolder _ProcessMonitor_

2) Navigate to the _Additional Components_ folder

   Double-click on _ProcessMonitor.zip_.  Highlight all files, right-click and select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ProcessMonitor/Copy.png|alt=Copy]]

3) Paste the Process Monitor files into _C:\Program Files\ProcessMonitor_

### Setup Process Monitor Menu Item

This procesdure will set up a menu item for Process Monitor in the _Administrative Tools_ menu.

1) Right-click on _procexp.exe_

   Select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ProcessMonitor/MenuCopy.png|alt=Copy Menu]]

2) Open the All Users _Administrative Tools_ menu folder

   Click on _Start_, right-click on _Administrative Tools_ and select _Open_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ProcessMonitor/MenuNavigate.png|alt=Navigate]]

3) Right-click within the Administrative Tools folder

   Right-click and select _Paste Shortcut_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ProcessMonitor/MenuPaste.png|alt=Paste Menu]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Process Explorer](Install-Process-Explorer) | [Top](Install-Process-Monitor) | [Install RML Utilities](Install-RML-Utilities) Next |
--- | --- | ---