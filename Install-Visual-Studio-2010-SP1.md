| Previous Setup SQLPS | [Manual Install](#manual-vs2010-sp1-install) | Setup KB2549864 Next |
--- | --- | ---

FineBuild can install and configure Visual Studio 2010 SP1 as part of the SQL Server install process.  If you do not want to install VS 2010 SP1, do not download it.

If you install SQL Server 2012 or SQL Server 2014, it is recommended that you also install VS 2010 SP1 and Install KB2549864.

If you are not installing SQL Server 2012 or SQL Server 2014, then there is no need to install VS 2010 SP1.

## Visual Studio 2010 SP1 Download

1) Download VS 2010 SP1 ISO file from the location below:

   https://my.visualstudio.com/Downloads?pid=963

2) Create a sub-folder of _Additional Components\_ called _VS2010SP1_

3) If you are installing on Windows 2008 R2 or below, mount the ISO file to a virtual DVD reader using a tool such as [Pismo File Mount](Pismo-File-Mount).

4) Browse the ISO file and copy all the contents to the _Additional Components\VS2010SP1_ folder

## FineBuild VS2010 SP1 Install

Automated silent installation of VS2010 SP1 is performed by Process Id **4ACA** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupVS2010SP1: | N/A | N/A | N/A |
| SQL2017 | /SetupVS2010SP1: | N/A | N/A | N/A |
| SQL2016 | /SetupVS2010SP1: | N/A | N/A | N/A |
| SQL2014 | /SetupVS2010SP1: | Yes | Yes | Yes |
| SQL2012 | /SetupVS2010SP1: | Yes | Yes | Yes |
| SQL2008R2 | /SetupVS2010SP1: | N/A | N/A | N/A |
| SQL2008 | /SetupVS2010SP1: | N/A | N/A | N/A |
| SQL2005 | /SetupVS2010SP1: | N/A | N/A | N/A |

[Top](Install-Visual-Studio-2010-SP1)

----

## Manual VS2010 SP1 Install

The following steps show what you would have to do to install VS2010 SP1 manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components\VS2010SP1_ folder

   Right-click on _Setup.exe_ and select _Run as Administrator_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/Explorer.png|alt=Explorer]]

2) If the User Account Control window is displayed

   Click _Yes_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/UACC.png|alt=UACC]]

3) Please wait until the VS2010 SP1 Preparation completes

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/WaitPrepare.png|alt=Wait for Preparation]]

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/WaitExam.png|alt=Wait for Server Examination]]

4) The Setup window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/Setup.png|alt=Setup]]

5) Accept the License Agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/License.png|alt=License]]

6) Wait while VS2010 SP1 is installed

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/Progress.png|alt=Progress]]

7) The installation is complete

   Click _Finish_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/PreRequisiteFixes/VisualStudio2010SP1/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous Setup SQLPS | [Top](Install-Visual-Studio-2010-SP1) | Setup KB2549864 Next |
--- | --- | ---