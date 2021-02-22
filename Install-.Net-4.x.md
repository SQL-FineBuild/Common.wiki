| Previous [Install Windows 2012 KB4019990](Install-Windows-2012-KB4019990) | [Manual Install](#manual-net-4x-install) | Setup [Setup Distributed Replay](Setup-Distributed-Replay) Next |
--- | --- | ---

FineBuild can install and configure .Net 4.x (.Net 4.5, through to .Net 4.8) as part of the SQL Server install process.

You must [Install .Net 3.5](Install-.Net-3.5) for all editions of SQL Server up to SQL2017, but SQL Server 2012 and above also requires that .Net 4.x is installed.  It is recommended that .Net 4.x is installed for all SQL Server installs on Windows 2008 or above, to minimise risks if .Net 4.x is installed at a later date.

For some editions of SQL Server or versions of Windows the install media for .Net 4.x must be downloaded, for others the install media is included.  The table below shows when you must do a download.

| Operating system | SQL Server Version | Other Editions |
--- | --- | ---
| [Windows 2008 or above](#download-for-windows-2008-or-above) | any | **[Download](#download-for-windows-2008-or-above)** |
| [Windows 2003 or below](#windows-2003-or-below) | any | **[Not Available](#windows-2003-or-below)** |

If you are installing .Net 4.6.2 or above on Windows 2012 R2 then you must also [Install Windows 2012 R2 KB4019990](Install-Windows-2012-R2-KB4019990).

---
### Download for Windows 2008 or above
This covers Windows 2019, Windows 2016, Windows 2012 R2, Windows 2012, Windows 2008 R2, Windows 2008, Windows 10, Windows 8.1, Windows 8, Windows 7 and Windows Vista

If you are installing on windows 2012 or above, then .Net 4.5 is built in to this version of Windows, but the updates to .Net 4.5 are not included with Windows and must be downloaded from the location shown below.

All of the .Net 4.x components are cumulative, you only need to install the version you wish to use on your system.  It is recommended that you install the latest version of .Net 4.x tha tis available, as this will reduce the possibility of errors if this is installed at a later date.

Download the .Net 4.x standalone install media from the location below and put it in to the _Additional Components_ folder.  Versions of .Net 4.x up to 4.7.2 are shown, but FineBuild will install the highest version of .Net 4.x that has been downloaded.

| .Net Version | Download Location |
--- | ---
| .Net 4.8 download | https://go.microsoft.com/fwlink/?linkid=2088631 |
| .Net 4.7.2 download | [https://go.microsoft.com/fwlink/?linkid=863265](https://go.microsoft.com/fwlink/?linkid=863265) |
| .Net 4.7.1 download | [https://www.microsoft.com/en-us/download/details.aspx?id=56116](https://www.microsoft.com/en-us/download/details.aspx?id=56116) |
| .Net 4.7 download | [https://www.microsoft.com/en-us/download/details.aspx?id=55167](https://www.microsoft.com/en-us/download/details.aspx?id=55167) |
| .Net 4.6.2 download | [https://www.microsoft.com/en-us/download/details.aspx?id=53344](https://www.microsoft.com/en-us/download/details.aspx?id=53344) |
| .Net 4.6.1 download | [https://www.microsoft.com/en-us/download/details.aspx?id=49982](https://www.microsoft.com/en-us/download/details.aspx?id=49982) |
| .Net 4.6 download | [https://www.microsoft.com/en-gb/download/details.aspx?id=48137](https://www.microsoft.com/en-gb/download/details.aspx?id=48137) |
| .Net 4.5.2 download | [https://www.microsoft.com/en-gb/download/details.aspx?id=42642](https://www.microsoft.com/en-gb/download/details.aspx?id=42642) |
| .Net 4.5.1 download | [https://www.microsoft.com/en-gb/download/details.aspx?id=40779](https://www.microsoft.com/en-gb/download/details.aspx?id=40779) |
| .Net 4.5 download | [https://go.microsoft.com/fwlink/?LinkId=225702](https://go.microsoft.com/fwlink/?LinkId=225702) |

---
### Windows 2003 or below
This covers Windows XP and Windows 2003

.Net 4.x cannot be installed on these operating systems.  No download is available.

---
## FineBuild .Net 4.x Install
Automated silent installation of .Net 4.x is performed by Process Id **2AQ** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupNet4x: | Yes | Yes | Yes |
| SQL2017 | /SetupNet4x: | Yes | Yes | Yes |
| SQL2016 | /SetupNet4x: | Yes | Yes | Yes |
| SQL2014 | /SetupNet4x: | Yes | Yes | Yes |
| SQL2012 | /SetupNet4x: | Yes | Yes | Yes |
| SQL2008R2 | /SetupNet4x: | No | No | No |
| SQL2008 | /SetupNet4x: | No | No | No |
| SQL2005 | /SetupNet4x: | No | No | No |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/SetupNet45:_ can also be used.

.Net 4.x will be installed automatically if you are installing SQL 2012 or above.  If you want to install .Net 4.x with other versions of SQL Server the following parameter should be added at run time:  _/SetupNet4x:Yes_

FineBuild also uses the following parameters to help install MDX Studio:

| Parameter | Default Value | Description |
--- | --- | ---
| /Net4xexe: | NDP**-x86-x64-AllOS-ENU.exe | Name of file containing .Net 4.x install media |

The wildcards will be resolved by FineBuild to take the highest version of .Net 4.x that is found in the _Additional Components_ folder.

[Top](Install-.Net-4.x)

----
## Manual .Net 4.x Install
The following steps show what you would have to do to install .Net 4.x manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on the following file:

   | .Net Version | File Name |
   --- | ---
   | .Net 4.8 Installer | NDP48-x86-x64-AllOS.exe |
   | .Net 4.7.2 Installer | NDP472-KB4054530-x86-x64-AllOS.exe |
   | .Net 4.7.1 Installer | NDP471-KB4033342-x86-x64-AllOS.exe |
   | .Net 4.7 Installer | NDP47-KB3186497-x86-x64-AllOS.exe |
   | .Net 4.6.2 Installer | NDP462-KB3151800-x86-x64-AllOS.exe |
   | .Net 4.6.1 Installer | NDP461-KB3102436-x86-x64-AllOS.exe |
   | .Net 4.6 Installer | NDP46-KB3045557-x86-x64-AllOS.exe |
   | .Net 4.5.2 Installer | NDP452-KB2901907-x86-x64-AllOS.exe |
   | .Net 4.5.1 Installer | NDP451-KB2858728-x86-x64-AllOS.exe |
   | .Net 4.5 Installer | dotnetfx45_full_x86_x64.exe |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/Explorer.png|alt=Explorer]]

2) If you get a File Security Warning message:

   Click _Run_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/FileSecurity.png|alt=File Security]]

3) If you get a User Account Control message:

   Click _Yes_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/UACC.png|alt=UACC]]

4) Wait while the .Net 4.x files are extracted

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/Extract.png|alt=Extract]]

5) Wait while the .Net Logo is displayed

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/NetLogo.png|alt=Logo]]

6) Accept the End User License Agreement

   Click _Install_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/License.png|alt=License]]

7) The Installation Progress window is displayed

   Please wait until the .Net 4.x install is complete

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/Progress.png|alt=Progress]]

8) The Installation is Complete window is displayed when the .Net 4.x upgrade is complete

   Click _Finish_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallNet4x/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Windows 2012 KB4019990](Install-Windows-2012-KB4019990) | [Top](Install-.Net-4.x) | [Setup Distributed Replay](Setup-Distributed-Replay) Next |
--- | --- | ---