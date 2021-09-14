| Previous [SQL Media Preparation](SQL-Media-Preparation) | [FineBuild Initialisation](FineBuild-Initialisation) Next |
--- | ---

Before FineBuild can be used, the install media must be prepared.  This section explains what needs to be done.

## Overview
The install media preparation includes downloading the items below.  Ensure you comply with your site standards regarding downloading, virus checking and licensing of this software. 

SQL Server 2012 can be installed on Windows Vista or Windows 2008 and above.

| Item | Description |
--- | ---
| **[Mandatory Items](#mandatory-items)** | [SQL Server Install Media](#sql-server-install-media) |
| | [Pre-Requisite media](#pre-requisite-media) |
| **[Optional Items](#optional-items)** | [Upgrades to SQL Install Media](#upgrades-to-sql-install-media) |
| | [SQL Service Packs and Cumulative Updates](#sql-service-packs-and-cumulative-updates) |
| | [Microsoft and Community Components](#microsoft-and-community-components) |
| | [Site-Specific Routines](#site-specific-routines) |

The install media for SQL Server 2012 supplied by Microsoft is is normally downloaded from the internet or supplied on a single DVD.  Each edition of SQL Server 2012 (e.g. Standard Edition, BI Edition) has its own set of install media.  When the preparation is complete, the install media will contain [SQL Media Folder Names](SQL-Media-Folder-Names) shown below, but you can also use [SQL Media Alternative Folder Names](SQL-Media-Alternative-Folder-Names):

| Folder | Description |
--- | ---
| SQL Install | Top-level folder containing all SQL Server install media |
| [Site SQL Files Folder](Site-SQL-Files-Folder) | Repository for files needed for a large-scale rollout of SQL FineBuild |
| Additional Components | Additional Microsoft and community components used in this build |
| SQL2012 | Folder to contain all SQL Server 2012 install media |
| FineBuild | Install scripts.  These are described in [FineBuild Components Inventory](FineBuild-Components-Inventory) |
| Service Packs | Service Pack and Hotfix install media |
| SQL2012_Std | SQL Server install media from Microsoft |

[[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/MediaPreparation/SQL2012MediaFolders.png|alt=SQL 2016 Media Folders]]

## Install Media Preparation Example
The procedure for preparing the install media for Standard Edition is described below.  A similar process is used to prepare the install media for all other SQL Server Editions except for Express Edition.  Please see [SQL Media Folder Names](SQL-Media-Folder-Names) for the folder names to use for other SQL Server editions.

The download locations given below were correct as of 19 December 2020, but they may change if new versions of these components are released or non-English versions are downloaded.  The file names given in the _SQL2012Config.xml_ configuration file for these components should be updated if the file name of a component has changed.  Products that have national language support for at least one non-English language are shown by a NLS value of _Y_.

### Mandatory Items
The following items must be completed before FineBuild can be used.

#### SQL Server Install Media
This section prepares the SQL install media for use by FineBuild.

1) Create a folder on a Network Drive

   This can be called _SQL Install_ or any other name you prefer

2) Create a sub-folder of _SQL Install_ to hold files needed for a large-scale rollout of SQL Server

   This can have any name you prefer.  See [Site SQL Files Folder](Site-SQL-Files-Folder) for details

3) Create a sub-folder of _SQL Install_ called _SQL2012_

4) Copy the SQL 2012 _FineBuild_ folder into the _SQL2012_ folder

5) Create a sub-folder of _SQL2012_ called _SQL2012_Std_

6) Copy into _SQL2012_Std_ the contents of install media DVD for SQL Server 2012 Standard Edition

   If your install media is in an ISO file, this can be browsed using [Pismo File Mount](Pismo-File-Mount)

#### Pre-Rrequisite media
The following items are required in order to allow the SQL Server install to run

1) Create a sub-folder of _SQL Install_ called _Additional Components_

   * This folder is used to hold all additional install media.  For some components, you will be told to put the media into a sub-folder of _Additional Components_
   * The same _Additional Components_ folder can be used for all versions of SQL FineBuild

2) It is recommended that the version of _NTRIGHTS.EXE_ and _REG.EXE_ supplied with FineBuild are replaced by versions from a trusted source

   See [Setup Utilities](Setup-Utilities) for details

3) If you are planning to install SQL 2012 on Windows 2012 R2 or Windows 8.1

   You must also install the following components:

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 3.5 | See [Install .Net 3.5](Install-.Net-3.5) | Y |
   | KB2919442 | See [Install Windows 2012 R2 KB2919442](Install-Windows-2012-R2-KB2919442) | N |
   | KB2919355 | See [Install Windows 2012 R2 KB2919355](Install-Windows-2012-R2-KB2919355) | N |
   | KB3090973 | See  [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973) | N |

4) If you are installing on Windows 8 or Windows 2012:

   You must also install the following components either before or as part of running SQL FineBuild:

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 3.5 | See [Install .Net 3.5](Install-.Net-3.5) | Y |

5) If you are planning to install SQL 2012 on Windows 7 or Windows 2008 R2:

   You must install the latest Service Pack for the operating system before running SQL FineBuild

6) If you are installing on Windows Vista or Windows 2008:

   You must install the latest Service Pack for the operating system, and also install the following components:

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 3.5 | See [Install .Net 3.5](Install-.Net-3.5) | Y |
   | Powershell V2 | See [Install Powershell V2](Install-Powershell-V2) | N |
   | Windows Installer 4.5 | See [Install Windows Installer 4.5](Install-Windows-Installer-4.5) | N |

### Optional Items
The following items are optional.  **If you do not want a given component then do not download it**.

#### Upgrades to SQL Install Media
FineBuild can optionally upgrade various components supplied in the SQL install media to more recent versions.  If you want to take advantage of this, then download the components listed below.

1) Download the following recommended updates to the SQL Server install media

   Copy the files into the _Additional Components_ folder

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 4.0 | See [Install .Net 4.0](Install-.Net-4.0) | Y |
   | .Net 4.x | See [Install .Net 4.x](Install-.Net-4.x) | Y |

#### SQL Service Packs and Cumulative Updates
FineBuild can optionally include SQL Server Service Packs and Cumulative Updates in the SQL install process.

1) Create a sub-folder of _SQL2012_ called _Service Packs_

2) Download the required Service Pack for SQL Server 2012

   The Service Pack must be placed in a sub-folder of the _\Service Packs_ folder, as shown in the table below.  All Service Packs are cumulative, so if you want to install Service Pack 3 you do not need to also install the previous Service Packs.

   | Component | Sub Folder | Download Location | NLS |
   --- | --- | --- | ---
   | SQL 2012 SP4 | SP4 | [KB4018073](https://www.microsoft.com/en-us/download/details.aspx?id=56040) | Y |
   | SQL 2012 SP3 | SP3 | [KB3072779](https://www.microsoft.com/en-us/download/details.aspx?id=49996) | Y |
   | SQL 2012 SP2 | SP2 | [KB2958429](https://www.microsoft.com/en-us/download/details.aspx?id=43340) | Y |
   | SQL 2012 SP1 | SP1 | [KB2674319](https://www.microsoft.com/en-us/download/details.aspx?id=35575) | Y |

   For more details see [Install SQL Service Pack](Install-SQL-Service-Pack)

3) Download the required Cumulative Update for the Service Pack

   The Cumulative Update must be placed in the same folder as the Service Pack (eg _\Service Packs\SP1_).  All Cumulative Updates for a Service Pack are cumulative, so if you install Cumulative Update 5 you do not need to also install the previous Cumulative Updates.

   SQL FineBuild uses the standard Microsoft CU discovery during an install to find the latest available CU.  Even though the _SQL2012Config.xml_ file only holds details of Cumulative Updates up to SP4 CU2, additional CU files do not need to be added unless you also intend to use the _FineFix_ process to apply future CUs, in which case the _SQL2012Config.xml_ file should be updated to hold details of the new CUs.

   The table below gives the KB Article to find the list of Cumulative Updates for your Service Pack.

   | Service Pack  | Cumulative Update List |
   --- | ---
   | SP4 | [KB4583465](https://support.microsoft.com/en-us/topic/kb4583465-description-of-the-security-update-for-sql-server-2012-sp4-gdr-january-12-2021-9e49671a-4f8e-1a71-ecc9-d9902d06242d) |
   | SP3 | [KB3133750](https://support.microsoft.com/en-us/kb/3133750) |
   | SP2 | [KB2983249](https://support.microsoft.com/en-us/kb/2983249) |
   | SP1 | [KB2772858](https://support.microsoft.com/kb/2772858) |
   | RTM | [KB2692828](https://support.microsoft.com/kb/2692828) |

   For more details see [Install SQL Cumulative Update](Install-SQL-Cumulative-Update)

#### Microsoft and Community Components
FineBuild can optionally include various Microsoft and Community components in the SQL install process.

1) The following Microsoft and Community components can be downloaded into the _Additional Components_ folder

   If you do not want a given component then do not download it.  It is suggested that where any of the Community components are used, **a donation is made to the author of the component**

   | Component | Download Location | NLS |
   --- | --- | ---
   | BOL Local Install | See [Install SQL Books Online Update](Install-SQL-Books-Online-Update) | Y |
   | Java DBC Driver | See [Install Java DBC Driver](Install-Java-DBC-Driver) | Y |
   | MDX Studio | See [Install MDX Studio](Install-MDX-Studio) | N |
   | OLE Provider for DB2 | See [Install OLE Provider for DB2](Install-OLE-Provider-for-DB2) | N |
   | Plan Explorer | See [Install Plan Explorer](Install-Plan-Explorer) | N |
   | Report Viewer Component | See [Install Report Viewer](Install-Report-Viewer) | N |
   | RML Utilities  | See [Install RML Utilities](Install-RML-Utilities) | N |
   | RS Linked Report Generator  | See [Install Linked Report Generator](Install-Linked-Report-Generator) | N |
   | RS Scripter  | See [Install Reporting Services Scripter](Install-Reporting-Services-Scripter) | N |
   | SQL Internals Viewer | See [Install SQL Internals Viewer](Install-SQL-Internals-Viewer) | N |
   | SQL Nexus | See [Install SQL Nexus](Install-SQL-Nexus) | N |
   | SQL Performance Dashboard | See [Install SQL Performance Dashboard](Install-SQL-Performance-Dashboard) | N |
   | SQL Server Best Practice Analyzer | See [Install SQL Best Practice Analyzer](Install-SQL-Best-Practice-Analyzer) | N |
   | SSDT-BI | See [Install SSDT-BI](Install-SSDT-BI) | Y |
   | SSIS Dimension Merge SCD | See [Install SSIS Dimension Merge SCD](Install-SSIS-Dimension-Merge-SCD) | N |
   | Sumatra PDF viewer | See [Install PDF Reader](Install-PDF-Reader) | Y |
   | Taskpad View custom report | See [Install Taskpad View Report](Install-Taskpad-View-Report) | N |
   | Windows Access Based Enumeration | See [Install Access Based Enumeration](Install-Access-Based-Enumeration) | N |
   | Windows Process Explorer | See [Install Process Explorer](Install-Process-Explorer) | N |
   | Windows Process Monitor | See [Install Process Monitor](Install-Process-Monitor) | N |
   | XML Notepad 2007 | See [Install XML Notepad](Install-XML-Notepad) | N |
   | Zoomit | See [Install Zoomit](Install-Zoomit) | N |

#### Site-Specific Routines

1) SQL FineBuild will use [AutoConfig Processing](AutoConfig-Processing) to install site-specific components and process site-specific scripts

   The following components are recommended to be included in [AutoConfig Processing](AutoConfig-Processing) _\SQLTools_ sub-folder:

   | Item | Description |
   --- | ---
   | | **Business Intelligence Tools** |
   | BI Developer Extensions | Toolkit for assisting BI Developers<br/>Wiki: https://bideveloperextensions.github.io/<br/>Download from _Visual Studio Marketplace_ |
   | Tabular Editor | The best design tool for SSAS Tabular Models<br/>Wiki: https://docs.tabulareditor.com/<br/>Download: https://github.com/otykier/TabularEditor/releases/latest |
   | | **Miscellaneous Tools** |
   | Notepad++ | Very good plain text editor<br/>Wiki: https://notepad-plus-plus.org/<br/>Download: https://notepad-plus-plus.org/downloads/ |

2) The SQL 2012 Standard Edition install media is now ready for use

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [SQL Media Preparation](SQL-Media-Preparation) | [Top](SQL-2012-Media-Preparation) | [FineBuild Initialisation](FineBuild-Initialisation) Next |
--- | --- | ---