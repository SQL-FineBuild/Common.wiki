| Previous [Install Windows 2003 KB925336](Install-Windows-2003-KB925336) | [Manual Install](#manual-windows-2003-kb933789-install) | [Install Windows 2003 KB937444](Install-Windows-2003-KB937444) Next |
--- | --- | ---

FineBuild can install and configure Windows 2003 KB933789 Permissions Fix as part of the SQL Server install process.

FineBuild requires that Windows 2003 KB933789 is installed prior to starting the main SQL Server install if you are running Windows 2003.

A bug exists in the Windows routine used by FineBuild to apply registry permissions, and the KB933789 hotfix fixes this bug.  If this fix is not installed on Windows 2003, the code in FineBuild that applies registry permissions will be bypassed.

The table below shows when you need to download this fix.

| Operating system | SQL Server Version | Express Edition | Other Editions |
--- | --- | --- | ---
| [Windows Vista or above](#download-for-windows-vista-or-above) | Any | Included | Included |
| [Windows 2003 and XP 64-bit](#download-for-windows-2003-and-xp-64-bit) | Any | **[Download](#download-for-windows-2003-and-xp-64-bit)** | **[Download](#download-for-windows-2003-and-xp-64-bit)** | 
| [Windows XP 32-bit](#download-for-windows-xp-32-bit) | Any | Not Available | Not Available |

### Download for Windows Vista or above
This covers Windows Windows Vista and above, Windows 2008 and above

If you are installing on Windows Vista or above, KB933789 is built in to this version of Windows.  No download or install is needed.

### Download for Windows 2003 and XP 64-bit
This covers 32-bit and 64-bit versions of Windows 2003, and 64-bit versions of Windows XP

Download the KB933789 fix from the location below and put it in to the _Additional Components_ folder.

| File | Location |
--- | ---
| KB933789 download | [https://support.microsoft.com/kb/933789](https://support.microsoft.com/kb/933789) |

### Download for Windows XP 32-bit
The KB933789 fix is not available for Windows XP 32-bit.  No download or install is possible.

## FineBuild Windows 2003 KB933789 Install
Automated silent installation of Windows 2003 KB933789 is performed by Process Id **2AL** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupKB933789: | N/A | N/A | N/A |
| SQL2017 | /SetupKB933789: | N/A | N/A | N/A |
| SQL2016 | /SetupKB933789: | N/A | N/A | N/A |
| SQL2014 | /SetupKB933789: | N/A | N/A | N/A |
| SQL2012 | /SetupKB933789: | N/A | N/A | N/A |
| SQL2008R2 | /SetupKB933789: | Yes | Yes | Yes |
| SQL2008 | /SetupKB933789: | Yes | Yes | Yes |
| SQL2005 | /SetupKB933789: | Yes | Yes | Yes |

If the install Windows 2003 KB933789 Permissions Fix processing is done, a reboot is required before this component can be used.

[Top](Install-Windows-2003-KB933789)

----
## Manual Windows 2003 KB933789 Install
The following steps show what you would have to do to install Windows 2003 KB933789 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder and double-click on the following file:

   | File | Location |
   -- | ---
   | 32-bit systems | WindowsServer2003-KB933789-x86-ENU.exe |
   | 64-bit systems | WindowsServer2003.WindowsXP-KB933789-x64-ENU.exe |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallWindows2003KB925336/KB933789Explorer.png|alt=Explorer]]

2) The Welcome screen is displayed.  Click _Next_ to continue.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallWindows2003KB925336/KB933789Welcome.png|alt=Welcome]] 

3) Accept the License Agreement.  Click _Next_ to continue.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallWindows2003KB925336/KB933789License.png|alt=License]]

4) Wait while the fix is applied.
 
5) The installation is complete.  Click _Finish_ to exit.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallWindows2003KB925336/KB933789Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Windows 2003 KB925336](Install-Windows-2003-KB925336) | [Top](Install-Windows-2003-KB933789) | [Install Windows 2003 KB937444](Install-Windows-2003-KB937444) Next |
--- | --- | ---