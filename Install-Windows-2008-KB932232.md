| Previous [Install Visual Studio 2005 SP1](Install-Visual-Studio-2005-SP1) | [Manual Install](#manual-kb932232-install) | [Install VS 2005 SP1 KB954961](Install-VS-2005-SP1-KB954961) Next |
--- | --- | ---

FineBuild can install and configure KB932232 VS2005 SP1 Windows 2008 Toleration Fix as part of the SQL Server install process.

If you are installing SQL Server 2005 on Windows 2008 or above you should [Install Visual Studio 2005 SP1](Install-Visual-Studio-2005-SP1) and also install this fix.

Download the KB932232 fix from the location below and put it in to the _Additional Components_ folder.

| File | Location |
--- | ---
| KB932232 download | [https://www.microsoft.com/en-gb/download/details.aspx?id=7524](https://www.microsoft.com/en-gb/download/details.aspx?id=7524) |

## FineBuild KB932232 Install

Automated silent installation of KB932232 is performed by Process Id **4ABB** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupKB932232: | N/A | N/A | N/A |
| SQL2017 | /SetupKB932232: | N/A | N/A | N/A |
| SQL2016 | /SetupKB932232: | N/A | N/A | N/A |
| SQL2014 | /SetupKB932232: | N/A | N/A | N/A |
| SQL2012 | /SetupKB932232: | N/A | N/A | N/A |
| SQL2008R2 | /SetupKB932232: | N/A | N/A | N/A |
| SQL2008 | /SetupKB932232: | N/A | N/A | N/A |
| SQL2005 | /SetupKB932232: | Yes | Yes | Yes |

[Top](Install-Windows-2008-KB932232)

----

## Manual KB932232 Install

The following steps show what you would have to do to install KB932232 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on the KB932232 install file _VS80sp1-KB932232-x86-ENU.exe_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupKB932232/Explore.png|alt=Explorer]]

2) The Confirmation message is displayed

   Click _OK_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupKB932232/Confirm.png|alt=Confirm]] 

3) Accept the License Agreement

   Click _I Accept_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupKB932232/License.png|alt=License]]

4) Wait while the fix is applied

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupKB932232/Progress.png|alt=Progress]] 

5) The installation is complete

   Click _OK_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/SetupVS2005Fixes/SetupKB932232/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Visual Studio 2005 SP1](Install-Visual-Studio-2005-SP1) | [Top](Install-Windows-2008-KB932232) | [Install VS 2005 SP1 KB954961](Install-VS-2005-SP1-KB954961) Next |
--- | --- | ---