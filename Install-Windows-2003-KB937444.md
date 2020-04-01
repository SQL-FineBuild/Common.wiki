| Previous [Install Windows 2003 KB933789](Install-Windows-2003-KB933789) | [Manual Install](#manual-windows-2003-kb937444-install) | [Install Windows 2008 KB956250](Install-Windows-2008-KB956250) Next |
--- | --- | ---

FineBuild can install and configure Windows 2003 KB937444 Filestream Fix as part of the SQL Server install process.

SQL 2008 and SQL 2008 R2 require that Windows 2003 KB937444 is installed prior to starting the main SQL Server install if you are running Windows 2003.  If remote access to Filestream data on Windows 2003 is required, then the KB937444 hotfix must be applied to Windows 2003.

The table below shows when you need to download this fix.

| Windows Version | SQL Server Version | Express Edition | Other Editions |
--- | --- | --- | ---
| [Windows Vista or above](#download-for-windows-vista-or-above) | Any | Included | Included |
| [Windows 2003 and XP 64-bit](#download-for-windows-2003-and-xp-64-bit) | Any | **[Download](#download-for-windows-2003-and-xp-64-bit)** | **[Download](#download-for-windows-2003-and-xp-64-bit)** | 
| [Windows XP 32-bit](#download-for-windows-xp-32-bit) | Any | Not Available | Not Available |

---

### Download for Windows Vista or above

This covers Windows Windows Vista and above, Windows 2008 and above

If you are installing on Windows Vista or above, KB937444 is built in to this version of Windows.  No download or install is needed.

---

### Download for Windows 2003 and XP 64-bit

This covers 32-bit and 64-bit versions of Windows 2003, and 64-bit versions of Windows XP

Download the KB937444 fix from the location below and put it in to the _Additional Components_ folder.

| File | Location |
--- | ---
| KB937444 download | [https://support.microsoft.com/kb/937444](https://support.microsoft.com/kb/937444) |

---

### Download for Windows XP 32-bit

The KB937444 fix is not available for Windows XP 32-bit.  No download or install is possible, and therefore it is not possible to use the Filestream feature on Windows XP 32-bit.

---

## FineBuild Windows 2003 KB937444 Install

Automated silent installation of Windows 2003 KB937444 is performed by Process Id **2AABC** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupKB937444: | N/A | N/A | N/A |
| SQL2017 | /SetupKB937444: | N/A | N/A | N/A |
| SQL2016 | /SetupKB937444: | N/A | N/A | N/A |
| SQL2014 | /SetupKB937444: | N/A | N/A | N/A |
| SQL2012 | /SetupKB937444: | N/A | N/A | N/A |
| SQL2008R2 | /SetupKB937444: | Yes | Yes | N/A |
| SQL2008 | /SetupKB937444: | Yes | Yes | N/A |
| SQL2005 | /SetupKB937444: | Yes | Yes | N/A |

If the install Windows 2003 KB937444 Filestream Fix processing is done, a reboot is required before this component can be used.

[Top](Install-Windows-2003-KB937444)

----
## Manual Windows 2003 KB937444 Install

The following steps show what you would have to do to install Windows 2003 KB937444 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on the following file:

   | OS Type | File |
   --- | ---
   | 32-bit systems | WindowsServer2003-KB937444-x86-ENU.exe |
   | 64-bit systems | WindowsServer2003.WindowsXP-KB937444-x64-ENU.exe |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB937444/KB937444Explorer.png|alt=Explorer]]

2) The Welcome screen is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB937444/KB937444Welcome.png|alt=Welcome]]

3) Accept the License Agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB937444/KB937444License.png|alt=License]]

4) Wait while the fix is applied.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB937444/KB937444Progress.png|alt=Progress]]

5) The installation is complete

   Click _Finish_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallKB937444/KB937444Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Windows 2003 KB933789](Install-Windows-2003-KB933789) | [Top](Install-Windows-2003-KB937444) | [Install Windows 2008 KB956250](Install-Windows-2008-KB956250) Next |
--- | --- | ---