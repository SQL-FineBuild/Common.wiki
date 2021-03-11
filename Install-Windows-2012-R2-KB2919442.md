| Previous Setup DCOM Security | [Manual Install](#manual-windows-2012-r2-kb2919442-install) | [Install Windows 2012 R2 KB2919355](Install-Windows-2012-R2-KB2919355) Next |
--- | --- | ---

FineBuild can install and configure Windows 2012 R2 KB2919442 Update 1 Pre-Requisite as part of the SQL Server install process.

SQL 2014 through to SQL 2017 requires that Windows 2012 R2 KB2919442 is installed prior to starting the main SQL Server install if you are running Windows 2012 R2.  It is also required that you [Install Windows 2012 R2 KB2919355](Install-Windows-2012-R2-KB2919355), and it is recommended that you [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973).

Download the KB2919442 fix from the location below and put it in to the _Additional Components_ folder:

| Item | Location |
--- | ---
| KB2919442 download | https://support.microsoft.com/kb/2919442 |

## FineBuild Windows 2012 R2 KB2919442 Install

Automated silent installation of Windows 2012 R2 KB2919442 is performed by Process Id **2ABAA** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupKB2919442: | N/A | N/A | N/A |
| SQL2017 | /SetupKB2919442: | Yes | Yes | Yes |
| SQL2016 | /SetupKB2919442: | Yes | Yes | Yes |
| SQL2014 | /SetupKB2919442: | Yes | Yes | Yes |
| SQL2012 | /SetupKB2919442: | Yes | Yes | Yes |
| SQL2008R2 | /SetupKB2919442: | N/A | N/A | N/A |
| SQL2008 | /SetupKB2919442: | N/A | N/A | N/A |
| SQL2005 | /SetupKB2919442: | N/A | N/A | N/A |

[Top](Install-Windows-2012-r2-kb2919442)

----
## Manual Windows 2012 R2 KB2919442 Install

The following steps show what you would have to do to install Windows 2012 R2 KB2919442 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on the following file:

   | OS Type | File |
   --- | ---
   | 32-bit systems | Windows8.1-KB2919442-x86.msu |
   | 64-bit systems | Windows8.1-KB2919442-x64.msu|

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919442/Explorer.png|alt=Explorer]]

2) The _File Security_ window is displayed

   Click _Open_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919442/FileSecurity.png|alt=File Security]]

3) The _Searching for Updates_ window is displayed

   Wait until this process is complete and the install will continue to the next window

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919442/Searching.png|alt=Searching for Updates]]

4) The _Standalone Installer_ window is displayed

   Click _Yes_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919442/StandaloneInstaller.png|alt=Standalone Installer]]

5) Wait while the fix is applied

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919442/Progress.png|alt=Progress]]

6) The installation is complete

   Click _Close_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919442/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous Setup DCOM Security | [Top](Install-Windows-2012-r2-kb2919442) | [Install Windows 2012 R2 KB2919355](Install-Windows-2012-R2-KB2919355) Next |
--- | --- | ---