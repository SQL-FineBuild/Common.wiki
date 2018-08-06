| Previous [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973) | [Manual Install](#manual-jre-install) | [Install .Net 2.0](Install-.Net-2.0) Next |
--- | --- | ---

FineBuild can install Java Runtime Environment (JRE) as part of the SQL Server install process.

**JRE** allows Java applications to be run on Windows.  It is included in FineBuild because it is a pre-requisite for the installation of PolyBase.

| Item | Location |
--- | ---
| JRE Home Page | [https://www.oracle.com/technetwork/java/index.html](http://www.oracle.com/technetwork/java/index.html) |
| JRE Download | [https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) |
| JRE Tutorial | [https://howtoprogramwithjava.com/java-tutorial-podcast-episode-1/](https://howtoprogramwithjava.com/java-tutorial-podcast-episode-1/) |

There is a wealth of other information about Java on the internet.

## FineBuild JRE Install
Automated silent installation of JRE is performed by Process Id **2AD** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupJRE: | No | No | No |
| SQL2017 | /SetupJRE: | No | No | No |
| SQL2016 | /SetupJRE: | No | No | No |
| SQL2014 | /SetupJRE: | No | No | No |
| SQL2012 | /SetupJRE: | No | No | No |
| SQL2008R2 | /SetupJRE: | No | No | No |
| SQL2008 | /SetupJRE: | No | No | No |
| SQL2005 | /SetupJRE: | No | No | No |

JRE will be automatically installed if you install any of the items below.  Otherwise if you want to install JRE, then you must supply the parameter _/SetupJRE:Yes_

&nbsp;&nbsp;&nbsp;&nbsp;[Install PolyBase](Install-PolyBase)

[Top](Install-JRE)

----

## Manual JRE Install
The following steps show what you would have to do to Setup JRE manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder, right-click on the installation file and select _Run as Administrator_

   | System | File |
   --- | ---
   | 64-bit systems | jre-8u45-windows-x64.exe |
   | 32-bit systems | jre-8u45-windows-i586.exe |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallJRE/Explorer.png|alt=Explorer]]

2) The User Account Control screen is displayed.  Click _Yes_ to continue.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallJRE/uacc.png|alt=UACC]]

3) The Welcome screen is displayed.  Click _Install_ to continue.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallJRE/Welcome.png|alt=Welcome]]

4) Wait while JRE is installed.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallJRE/Progress.png|alt=Progress]]

5) The installation is complete.  Click _Close_ to exit.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLInstall/PreRequisites/InstallJRE/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2016 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973) | [Top](Install-JRE) | [Install .Net 2.0](Install-.Net-2.0) Next |
--- | --- | ---