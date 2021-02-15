| Previous Install Windows 2012 R2 KB2919355 | [Manual Install](#manual-windows-2012-r2-kb3090973-install) | [Setup Slipstream Install Media](Setup-Slipstream-Install-Media) Next |
--- | --- | ---

FineBuild can install Windows 2012 R2 KB3090973 MSDTC Fix as part of the SQL Server install process.

The KB3090973 fix allows Windows 2012 R2 to connect SQL Server to MSDTC after an Availability Group or a Windows Cluster failover.

The table below shows when you need to download this fix.

| Operating system | SQL Server Version | Express Edition | Other Editions |
--- | --- | --- | ---
| Windows 2016 or above | Any | Included | Included |
| Windows 2012 R2 | SQL 2012 and above | Not Available| **[Download](#download-for-windows-2012-r2)** | 
| Windows 2012 or below | Any | Not Available | Not Available |

If you need to do a download, then choose the correct process for your operating system.:

[Windows 2016 or above](#download-for-windows-2016-or-above)
[Windows 2012 R2](#download-for-windows-2012-r2)
[Windows 2012 or below](#download-for-windows-2012-or-below)

### Download for Windows 2016 or above

This covers Windows Windows 2016 and Windows 10

If you are installing on Windows 2016 or above, KB3090973 is built in to this version of Windows.  No download or install is needed.

---

### Download for Windows 2012 R2

This covers Windows 2012 R2 and Windows 10

Download the KB3090973 fix from the location below and put it in to the _Additional Components_ folder.

| Item | Location |
--- | ---
| KB3090973 download | [https://support.microsoft.com/kb/3090973](https://support.microsoft.com/kb/3090973) |

---

### Download for Windows 2012 or below

This covers Windows 2012 and Windows 8, plus all older operating systems

The KB3090973 fix does not appear to be needed for Windows 2012.  No download or install is needed.

The KB3090973 fix is not available for older operation systems.  No download or install is possible.

## FineBuild Windows 2012 R2 KB3090973 Install

Automated silent installation of Windows 2012 R2 KB3090973 is performed by Process Id **2AAFC** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupKB3090973: | Yes | Yes | N/A |
| SQL2017 | /SetupKB3090973: | Yes | Yes | N/A |
| SQL2016 | /SetupKB3090973: | Yes | Yes | N/A |
| SQL2014 | /SetupKB3090973: | Yes | Yes | N/A |
| SQL2012 | /SetupKB3090973: | Yes | Yes | N/A |
| SQL2008R2 | /SetupKB3090973: | N/A | N/A | N/A |
| SQL2008 | /SetupKB3090973: | N/A | N/A | N/A |
| SQL2005 | /SetupKB3090973: | N/A | N/A | N/A |

If the Setup Windows 2012 R2 KB3090973 MSDTC Fix processing is done, a reboot is required before this component can be used.

[Top](Install-Windows-2012-R2-KB3090973)

----

## Manual Windows 2012 R2 KB3090973 Install

The following steps show what you would have to do to Setup Windows 2012 R2 KB3090973 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder and double-click on the following file:

   | Platform | File |
   --- | ---
   | 64-bit systems | Windows8.1-KB3090973-x64.msu |
   | 32-bit systems | Windows8.1-KB3090973-x86.msu |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/SetupMSDTC/InstallKB3090973/Explorer.png|alt=Explorer]]


2) The Preparation screen is displayed

   Wait until this stage is complete

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/SetupMSDTC/InstallKB3090973/Prepare.png|alt=Prepare]]


3) The Confirmation screen is displayed

   Click _Yes_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/SetupMSDTC/InstallKB3090973/Confirm.png|alt=Confirm]]

4) Wait while the fix is applied

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/SetupMSDTC/InstallKB3090973/Progress.png|alt=Progress]]

5) The installation is complete

   Click _Restart_ or _Close_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/SetupMSDTC/InstallKB3090973/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2016 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous Install Windows 2012 R2 KB2919355 | [Top](Install-Windows-2012-R2-KB3090973) | [Setup Slipstream Install Media](Setup-Slipstream-Install-Media) Next |
--- | --- | ---