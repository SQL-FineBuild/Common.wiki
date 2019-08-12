|Previous Setup SQLPS | [Manual Install](#manual-vs2005-sp1-install) | [Install Windows 2008 KB932232](Install-Windows-2008-KB932232) Next |
--- | --- | ---

FineBuild can install and configure Visual Studio 2005 SP1 as part of the SQL Server install process.

If you do not want to install VS 2005 SP1, do not download it.

If you install SQL Server 2005, it is recommended that you also install VS 2005 SP1.  If you are running on Windows 2008 or above, you should also [Install Windows 2008 KB932232](Install-Windows-2008-KB932232).

If you are not installing SQL Server 2005, then there is no need to install VS 2005 SP1.

Download VS 2005 SP1 from the location below and put it in to the _Additional Components_ folder.

| File | Location |
--- | ---
| VS 2005 SP1 download.  The Team Suite version is needed | [https://www.microsoft.com/download/en/details.aspx?id=5553](https://www.microsoft.com/download/en/details.aspx?id=5553) |

## FineBuild VS2005 SP1 Install

Automated silent installation of VS2005 SP1 is performed by Process Id **4ABA** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupVS2005SP1: | N/A | N/A | N/A |
| SQL2017 | /SetupVS2005SP1: | N/A | N/A | N/A |
| SQL2016 | /SetupVS2005SP1: | N/A | N/A | N/A |
| SQL2014 | /SetupVS2005SP1: | N/A | N/A | N/A |
| SQL2012 | /SetupVS2005SP1: | N/A | N/A | N/A |
| SQL2008R2 | /SetupVS2005SP1: | N/A | N/A | N/A |
| SQL2008 | /SetupVS2005SP1: | N/A | N/A | N/A |
| SQL2005 | /SetupVS2005SP1: | Yes | Yes | Yes |

If you are installing on Windows XP or Windows 2003 and get a message _Error 1718. File FileName was rejected by digital signature policy_ please [Install Windows 2003 KB925336](Install-Windows-2003-KB925336) before rerunning this install.

[Top](Install-Visual-Studio-2005-SP1)

----

## Manual VS2005 SP1 Install

The following steps show what you would have to do to install VS2005 SP1 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on the Visual Studio SP1 install file _VS80sp1-KB926601-x86-ENU.exe_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupVS2005SP1/Explorer.png|alt=Explorer]]

2) Please wait until the Extract completes

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupVS2005SP1/Extract.png|alt=Extract]] 

2) Please wait until the VS2005 SP1 Preparation completes

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupVS2005SP1/Prepare.png|alt=Prepare]] 

2) The Confirmation message is displayed

   Click _OK_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupVS2005SP1/Confirm.png|alt=Confirm]] 

3) Accept the License Agreement

   Click _I Accept_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupVS2005SP1/License.png|alt=License]]

4) Wait while VS2005 SP1 is installed

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupVS2005SP1/Progress.png|alt=Progress]] 

5) The installation is complete

   Click _OK_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupVS2005SP1/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous Setup SQLPS | [Top](Install-Visual-Studio-2005-SP1) | [Install Windows 2008 KB932232](Install-Windows-2008-KB932232) Next |
--- | --- | ---