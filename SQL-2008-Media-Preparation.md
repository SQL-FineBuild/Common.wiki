| Previous [SQL Media Preparation](SQL-Media-Preparation) | [FineBuild Initialisation](FineBuild-Initialisation) Next |
--- | ---

Before FineBuild can be used, the install media must be prepared.  This section explains what needs to be done.

## Overview
The install media preparation includes downloading the items below.  Ensure you comply with your site standards regarding downloading, virus checking and licensing of this software. 

SQL Server 2008 can be installed on Windows XP or Windows 2003 and above through to Windows 8.1 or Windows 2012 R2.  SQL Server 2008 can **not** be installed on Windows 10 or Windows 2016 or above.

| Item | Description |
--- | ---
| **[Mandatory Items](#mandatory-items)** | [SQL Server Install Media](#sql-server-install-media) |
| | [Pre-Requisite media](#pre-requisite-media) |
| **[Optional Items](#optional-items)** | [Upgrades to SQL Install Media](#upgrades-to-sql-install-media) |
| | [SQL Service Packs and Cumulative Updates](#sql-service-packs-and-cumulative-updates) |
| | [Microsoft and Community Components](#microsoft-and-community-components) |
| | [Site-Specific Routines](#site-specific-routines) |

Each of the editions Express, Workgroup, Web, Standard, Enterprise, and Developer Editions has its own install media.  You should obtain the correct media for the edition you want to install.  The install media for SQL Server 2008 supplied by Microsoft is normally downloaded from the internet or supplied on a single ISO file.  When the preparation is complete, the install media will contain [SQL Media Folder Names](SQL-Media-Folder-Names) shown below, but you can also use [SQL Media Alternative Folder Names](SQL-Media-Alternative-Folder-Names):

| Folder | Description |
--- | ---
| SQL Install | Top-level folder containing all SQL Server install media |
| [Site SQL Files Folder](Site-SQL-Files-Folder) | Repository for files needed for a large-scale rollout of SQL FineBuild |
| Additional Components | Additional Microsoft and community components used in this build |
| SQL2008 | Folder to contain all SQL Server 2008 install media |
| FineBuild | Install scripts.  These are described in [FineBuild Components Inventory](FineBuild-Components-Inventory) |
| Service Packs | Service Pack and Hotfix install media |
| SQL2008_Ent | SQL Server install media from Microsoft |

[[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Preparation/MediaPreparation/SQL2008MediaFolders.png|alt=SQL 2008 Media Folders]]

## Install Media Preparation Example
The procedure for preparing the install media for Enterprise Edition is described below.  A similar process is used to prepare the install media for all other SQL Server Editions except for Express Edition.  Please see [SQL Media Folder Names](SQL-Media-Folder-Names) for the folder names to use for other SQL Server editions.

The download locations given below were correct as of 19 December 2020, but they may change if new versions of these components are released or non-English versions are downloaded.  The file names given in the _SQL2008Config.xml_ configuration file for these components should be updated if the file name of a component has changed.  Products that have national language support for at least one non-English language are shown by a NLS value of _Y_.

### Mandatory Items
The following items must be completed before FineBuild can be used.

#### SQL Server Install Media
This section prepares the SQL install media for use by FineBuild.

1) Create a folder on a Network Drive

   This can be called _SQL Install_ or any other name you prefer

2) Create a sub-folder of _SQL Install_ to hold files needed for a large-scale rollout of SQL Server

   This can have any name you prefer.  See [Site SQL Files Folder](Site-SQL-Files-Folder) for details

3) Create a sub-folder of _SQL Install_ called _SQL2008_

4) Copy the SQL 2008 _FineBuild_ folder into the _SQL2008_ folder

5) Create a sub-folder of _SQL2008_ called _SQL2008_Ent_

6) Copy into _SQL2008_Ent_ the contents of install media DVD for SQL Server 2008

   If your install media is in an ISO file, this can be browsed using [Pismo File Mount](Pismo-File-Mount)

#### Pre-Requisite media
The following items are required in order to allow the SQL Server install to run

1) Create a sub-folder of _SQL Install_ called _Additional Components_

   * This folder is used to hold all additional install media.  For some components, you will be told to put the media into a sub-folder of _Additional Components_
   * The same _Additional Components_ folder can be used for all versions of SQL FineBuild

2) It is recommended that the version of _NTRIGHTS.EXE_ and _REG.EXE_ supplied with FineBuild are replaced by versions from a trusted source

   See [Setup Utilities](Setup-Utilities) for details

3) If you are installing on Windows 7 or Windows 2008R2 or above:

   You must install following components either before or as part of running SQL FineBuild:

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 3.5 | See [Install .Net 3.5](Install-.Net-3.5) | Y |

4) If you are installing on Windows Vista or Windows 2008:

   You must install following components either before or as part of running SQL FineBuild:

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 3.5 | See [Install .Net 3.5](Install-.Net-3.5) | Y |
   | Windows Installer 4.5 | See [Install Windows Installer 4.5](Install-Windows-Installer-4.5) | N |

   **Note** The .Net 3.5 component must be installed before .Net 4, otherwise it will not install correctly.  However, the .Net 4 component is included with Windows Update and may already be installed on your server.  In this situation you must re-install Windows and allow SQL FineBuild to install these components in the correct order

5) If you are installing on Windows XP or Windows 2003:

   You must install following components either before or as part of running SQL FineBuild:

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 3.5 | See [Install .Net 3.5](Install-.Net-3.5) | Y |
   | Windows 2003 Permissions fix | See [Install Windows 2003 KB933789](Install-Windows-2003-KB933789) | N |
   | Windows 2003 Filestream Fix | See [Install Windows 2003 KB937444](Install-Windows-2003-KB937444) | N |
   | Windows Installer 4.5 | See [Install Windows Installer 4.5](Install-Windows-Installer-4.5) | N |

### Optional Items
The following items are optional.  **If you do not want a given component then do not download it**.

#### Upgrades to SQL Install Media
FineBuild can optionally upgrade various components supplied in the SQL install media to more recent versions.  If you want to take advantage of this, then download the components listed below.

1) Download the follolwing recommended updates to the SQL Server install media

   Copy the files into the _Additional Components_ folder

   | Component | Download Location | NLS |
   --- | --- | ---
   | .Net 4.0 | See [Install .Net 4.0](Install-.Net-4.0) | Y |
   | .Net 4.x | See [Install .Net 4.x](Install-.Net-4.x) | Y |
   | Powershell V2 | See [Install PowerShell V2](Install-PowerShell-V2) | N |

2) If you [Install .Net 4.0](Install-.Net-4.0) on Windows 2003:

   You must also [Install KB925336](Install-KB925336)

#### SQL Service Packs and Cumulative Updates
FineBuild can optionally include SQL Server Service Packs and Cumulative Updates in the SQL install process.

1) Create a sub-folder of _SQL2008_ called _Service Packs_

2) Download the required Service Pack for SQL Server 2008

   The Service Pack must be placed in a sub-folder of the _\Service Packs_ folder, as shown in the table below.  All Service Packs are cumulative, so if you want to install Service Pack 3 you do not need to also install the previous Service Packs.

   | Component | Sub Folder | Download Location | NLS |
   --- | --- | --- | ---
   | SQL 2008 SP4 | SP4 | [KB2979596](https://www.microsoft.com/en-gb/download/details.aspx?id=44278) | Y |
   | SQL 2008 SP3 | SP3 | [KB2546951](https://www.microsoft.com/en-us/download/details.aspx?id=27594) | Y |
   | SQL 2008 SP2 | SP2 | [KB2285068](https://www.microsoft.com/en-us/download/details.aspx?id=12548) | Y |
   | SQL 2008 SP1 | SP1 | [KB968369](https://www.microsoft.com/en-us/download/details.aspx?id=20302) | Y |

   For more details see [Install SQL Service Pack](Install-SQL-Service-Pack)

3) Download the required Cumulative Update for the Service Pack

   The Cumulative Update must be placed in the same folder as the Service Pack (eg _\Service Packs\SP3_).  All Cumulative Updates for a Service Pack are cumulative, so if you install Cumulative Update 5 you do not need to also install the previous Cumulative Updates.

   The _SQL2008Config.xml_ configuration file holds details of Cumulative Updates up to SP4 CU1.  If additional Cumulative Updates have been downloaded, update the configuration file accordingly.

   The table below gives the KB Article to find the list of Cumulative Updates for your Service Pack

   | Service Pack | Cumulative Update List |
   --- | ---
   | SP4 | [KB4342844](https://support.microsoft.com/en-us/topic/kb4342844-information-about-the-latest-sql-server-2008-and-sql-server-2008-r2-builds-0bb1798b-dc4a-122d-66c4-e857bb38811a) |
   | SP3 | [KB2629969](https://support.microsoft.com/kb/2629969) |
   | SP2 | [KB2402659](https://support.microsoft.com/kb/2402659) |
   | SP1 | [KB970365](https://support.microsoft.com/kb/970365) |
   | RTM | [KB956909](https://support.microsoft.com/kb/956909) |

   For more details see [Install SQL Cumulative Update](Install-SQL-Cumulative-Update)

4) Download the SQL Server Native Client (SNAC) update, if one has been published for the CU

   See [Install SNAC update](Install-SNAC-update) for details

5) Special items for SQL 2008 SP4

   If you download SQL 2008 SP4, it is recommended that you also download the fix below into the _Service Packs\SP4_ folder.  This is known within FineBuild as CU2 for SP4, and is the most recent publicly available fix for SQL Server 2008, and provides TLS 1.2 support for SQL 2008

   | Component | Download Location | NLS |
   --- | --- | ---
   | SP4 Security Fix KB 3135244 | [https://support.microsoft.com/en-us/hotfix/kbhotfix?kbnum=3144113&kbln=en-us](https://support.microsoft.com/en-us/hotfix/kbhotfix?kbnum=3144113&kbln=en-us) | Y |

#### Microsoft and Community Components
FineBuild can optionally include various Microsoft and Community components in the SQL install process.

1) Download the following Microsoft and Community components into the _Additional Components_ folder

   If you do not want a given component then do not download it.  It is suggested that where any of the Community components are used, **a donation is made to the author of the component**

   | Component | Download Location | NLS |
   --- | --- | ---
   | BIDS Helper | See [Install BIDS Helper](Install-BIDS-Helper) | N |
   | BOL Update Oct 2009 | See [Install SQL Books Online update](Install-SQL-Books-Online-update) | Y |
   | DTS Backup 2000 | See [Install DTS Backup 2000](Install-DTS-Backup-2000) | N |
   | DTS Designer | See [Install DTS Designer](Install-DTS-Designer) | N |
   | Extended Events Manager | See [Install Extended Events Manager](Install-Extended-Events-Manager) | N |
   | Java DBC Driver | See [Install Java DBC Driver](Install-Java-DBC-Driver) | Y |
   | MDX Studio | See [Install MDX Studio](Install-MDX-Studio) | N |
   | Notification Services | See [Install Notification Services](Install-Notification-Services) | N |
   | OLE Provider for DB2 | See [Install OLE Provider for DB2](Install-OLE-Provider-for-DB2) | N |
   | Plan Explorer | See [Install Plan Explorer](Install-Plan-Explorer) | N |
   | Plan Explorer SSMS Addin | See [Install Plan Explorer SSMS Addin](Install-Plan-Explorer-SSMS-Addin) | N |
   | Report Viewer Component | See [Install Report Viewer](Install-Report-Viewer) | N |
   | RML Utilities  | See [Install RML Utilities](Install-RML-Utilities) | N |
   | RS Linked Report Generator  | See [Install Linked Report Generator](Install-Linked-Report-Generator) | N |
   | RS Scripter  | See [Install Reporting Services Scripter](Install-Reporting-Services-Scripter) | N |
   | SQL Cache Manager | See [Install SQL Cache Manager](Install-SQL-Cache-Manager) | N |
   | SQL Internals Viewer | See [Install SQL Internals Viewer](Install-SQL-Internals-Viewer) | N |
   | SQL Nexus | See [Install SQL Nexus](Install-SQL-Nexus) | N |
   | SQL Performance Dashboard | See [Install SQL Performance Dashboard](Install-SQL-Performance-Dashboard) | N |
   | SSIS Dimension Merge SCD | See [Install SSIS Dimension Merge SCD](Install-SSIS-Dimension-Merge-SCD) | N |
   | SSIS Raw File reader | See [Install SSIS Raw File Reader](Install-SSIS-Raw-File-Reader) | N |
   | Sumatra PDF viewer | See [Install PDF Reader](Install-PDF-Reader) | Y |
   | System Views Map | See [Install System Views Map](Install-System-Views-Map) | N |
   | Taskpad View custom report | See [Install Taskpad View Report](Install-Taskpad-View-Report) | N |
   | Visual Studio 2005 SP1 fix for SQL 2008 R2 | See [Install VS 2005 SP1 KB954961](Install-VS-2005-SP1-KB954961) | N |
   | Windows Access Based Enumeration | See [Install Access Based Enumeration](Install-Access-Based-Enumeration) | N |
   | Windows Process Explorer | See [Install Process Explorer](Install-Process-Explorer) | N |
   | Windows Process Monitor | See [Install Process Monitor](Install-Process-Monitor) | N |
   | XML Notepad 2007 | See [Install XML Notepad](Install-XML-Notepad) | N |
   | ZoomIt | See [Install ZoomIt](Install-ZoomIt) | N |

#### Site-Specific Routines

1) SQL FineBuild will use [AutoConfig Processing](AutoConfig-Processing) to install site-specific components and process site-specific scripts

   The following components are recommended to be included in [AutoConfig Processing](AutoConfig-Processing) _\SQLTools_ sub-folder:

   | Item | Description |
   --- | ---
   | | **Miscellaneous Tools** |
   | Notepad++ | Very good plain text editor<br/>Wiki: https://notepad-plus-plus.org/<br/>Download: https://notepad-plus-plus.org/downloads/ |

2) The SQL 2008 Enterprise Editon install media is now ready for use

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [SQL Media Preparation](SQL-Media-Preparation) | [Top](SQL-2008-Media-Preparation) | [FineBuild Initialisation](FineBuild-Initialisation) Next |
--- | --- | ---