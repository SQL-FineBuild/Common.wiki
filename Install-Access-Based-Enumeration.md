| Previous [Install SSDT](Install-SSDT) | [Manual Install](#manual-access-based-enumeration-install) | [Install Extended Events Manager](Install-Extended-Events-Manager) Next |
--- | --- | ---

FineBuild can install and configure Windows Access Based Enumeration (ABE) as part of the SQL Server install process.  If you do not want to include Access Based Enumeration in your FineBuild install, then do not download it.

**Access Based Enumeration** is written by Microsoft.  It was chosen to be included in FineBuild because it prevents users who do not have access to the server from discovering information about shares and other details for the server.  Access-based enumeration should be activated for all SQL Server machines.

Access-based enumeration was introduced as an optional component in Windows Server 2003 SP1 and can also be installed on Windows 2008.  It is a standard part of Windows 2008 R2 and above, but it still needs to be configured.

| Item | Link |
--- | ---
| Access Based Enumeration home page | https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd772681(v=ws.10) |
| Access Based Enumeration download | https://web.archive.org/web/20100108150724/http://www.microsoft.com/downloads/details.aspx?FamilyID=04a563d9-78d9-4342-a485-b030ac442084&displaylang=en |
| | The x86 download must be named: _ABEUIx86.msi_.  The x64 download must be named: _ABEUIx64.msi_ |
| Access Based Enumeration tutorial | http://techgenix.com/implementing-access-based-enumeration-windows-server-2003/ |

## Security Compliance

Access Based Enumeration helps to reduce the surface area of the host server.  If you setup [Security Compliance](Security-Compliance) then Access Based Enumeration will always be implemented.

## FineBuild Access Based Enumeration Install

Automated silent installation of Access Based Enumeration is performed by Process Id **4TA** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupABE: | Yes | Yes | Yes |
| SQL2017 | /SetupABE: | Yes | Yes | Yes |
| SQL2016 | /SetupABE: | Yes | Yes | Yes |
| SQL2014 | /SetupABE: | Yes | Yes | Yes |
| SQL2012 | /SetupABE: | Yes | Yes | Yes |
| SQL2008R2 | /SetupABE: | Yes | Yes | Yes |
| SQL2008 | /SetupABE: | Yes | Yes | Yes |
| SQL2005 | /SetupABE: | Yes | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/InstABE:_ can also be used.

FineBuild also uses the following parameters to help install Access Based Enumeration:

| Parameter | Platform | Default Value | Description |
--- | --- | --- | ---
| /ABEX86msi: | 32-bit | ABEUIx86.msi | Name of Access Based Enumeration install file |
| /ABEX64msi: | 64-bit | ABEUIx64.msi | Name of Access Based Enumeration install file |

Access Based Enumeration cannot be installed on a Windows Core operating system.

The FineBuild install for Access Based Enumeration includes the following:

* [Install Access Based Enumeration](#install-access-based-enumeration)
* [Configure ABE](#configure-abe)

[Top](Install-Access-Based-Enumeration)

----

## Manual Access Based Enumeration Install

The following steps show what you would have to do to install Access Based Enumeration manually.  FineBuild does all of this work for you automatically.

### Install Access Based Enumeration

1) Navigate to the _Additional Components_ folder and double-click on the relevant file:

   | OS | File |
   --- | ---
   | 32-bit systems | ABEUIx86.msi |
   | 64-bit systems | ABEUIx64.msi |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Explorer.png|alt=Explorer]]

2) The Welcome screen is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Welcome.png|alt=Welcome]]

3) Accept the license agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/License.png|alt=License]]

4) Use the default installation folder

   Select the option to install for _Everyone_, then click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Location.png|alt=Location]]

5) Select the option to _Enable Access-based enumeration on all existing folders_

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Enumeration.png|alt=Enumeration]]

6) Confirm the installation parameters

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Ready.png|alt=Ready]]

7) The installation is complete

   Click _Close_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Complete.png|alt=Complete]]

### Configure ABE

This section describes how to configure Access-Based Enumeration to protect files and folders on the server from discovery by unauthorized users.

1) To configure Access-based enumeration, click on _CmdHere.bat_

   Type the following command and press _Enter_
   ```
   ABECMD /enable /all
   ```
   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Enable.png|alt=Enable]]

2) The following message should be displayed:

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ABE/Confirm.png|alt=Confirm]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install SSDT](Install-SSDT) | [Top](Install-Access-Based-Enumeration) | [Install Extended Events Manager](Install-Extended-Events-Manager) Next |
--- | --- | ---