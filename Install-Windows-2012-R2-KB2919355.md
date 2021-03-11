| Previous [Install Windows 2012 R2 KB2919442](Install-Windows-2012-R2-KB2919442) | [Manual Install](#manual-windows-2012-r2-kb2919355-install) | [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973) Next |
--- | --- | ---

FineBuild can install and configure Windows 2012 R2 KB2919355 Update 1 as part of the SQL Server install process.

SQL 2014 through to SQL 2017 requires that Windows 2012 R2 KB2919355 is installed prior to starting the main SQL Server install if you are running Windows 2012 R2.  KB2919355 requires that you also [Install Windows 2012 R2 KB2919442](Install-Windows-2012-R2-KB2919442), and it is recommended thgat you also [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973).

Download the KB2919355 fix from the location below and put it in to the _Additional Components_ folder:

| Item | Location |
--- | ---
| KB2919355 download | https://support.microsoft.com/kb/2919355 |

## FineBuild Windows 2012 R2 KB2919355 Install

Automated silent installation of Windows 2012 R2 KB2919355 is performed by Process Id **2ABAB** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupKB2919355: | N/A | N/A | N/A |
| SQL2017 | /SetupKB2919355: | Yes | Yes | Yes |
| SQL2016 | /SetupKB2919355: | Yes | Yes | Yes |
| SQL2014 | /SetupKB2919355: | Yes | Yes | Yes |
| SQL2012 | /SetupKB2919355: | Yes | Yes | Yes |
| SQL2008R2 | /SetupKB2919355: | N/A | N/A | N/A |
| SQL2008 | /SetupKB2919355: | N/A | N/A | N/A |
| SQL2005 | /SetupKB2919355: | N/A | N/A | N/A |

If the install Windows 2012 R2 KB2919355 Update 1 processing is done, a reboot is required before this component can be used.

[Top](Install-Windows-2003-KB2919355)

----
## Manual Windows 2012 R2 KB2919355 Install

The following steps show what you would have to do to install Windows 2012 R2 KB2919355 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on the following file:

   | OS Type | File |
   --- | ---
   | 32-bit systems | Windows8.1-KB2919355-x86.msu |
   | 64-bit systems | Windows8.1-KB2919355-x64.msu |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919355/Explorer.png|alt=Explorer]]

2) The _File Security_ window is displayed

   Click _Open_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919355/FileSecurity.png|alt=File Security]]

3) The _Searching for Updates_ window is displayed

   Wait until this process is complete and the install will continue to the next window

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919355/Searching.png|alt=Searching for Updates]]

4) The _Standalone Installer_ window is displayed

   Click _Yes_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919355/StandaloneInstaller.png|alt=Standalone Installer]]

5) The _Copying packages_ window is displayed

   Wait until this process is complete and the install will continue to the next window

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919355/Copying.png|alt=Copying packages]]

6) Wait while the fix is applied

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919355/Progress.png|alt=Progress]]

7) The installation is complete

   Click _Close_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB2919355/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Windows 2012 R2 KB2919442](Install-Windows-2012-R2-KB2919442) | [Top](Install-Windows-2012-R2-KB2919355) | [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973) Next |
--- | --- | ---