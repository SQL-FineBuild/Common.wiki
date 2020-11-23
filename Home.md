# SQL FineBuild Wiki

SQL FineBuild provides 1-click install and best-practice configuration on Windows of SQL Server 2019 down to SQL Server 2005.

If you are new to SQL FineBuild, please look at [SQL FineBuild Quickstart](SQL-FineBuild-Quickstart)

This Wiki provides the documentation for SQL FineBuild is divided into the following sections:
* [SQL FineBuild Overview](#sql-finebuild-overview)
* [Install Preparation](#install-preparation)
* [SQL Install](#sql-install)
* [SQL Fixes Install](#sql-fixes-install)
* [Extra Components Install](#extra-components-install)
* [SQL Server Configuration](#sql-server-configuration)
* [User Profile Configuration](#user-profile-configuration)

[![Visitor Count](https://clustrmaps.com/map_v2.png?cl=d6edc7&w=a&t=m&d=dQhVaNXSFwWlCqgIChhhGXABtpj34XG7JqtjDeQ-oZU&co=3683ba)](https://clustrmaps.com/site/1abob)

About half the documentation for SQL FineBuild still exists only on the Wayback Machine copy of the legacy [SQL FineBuild CodePlex site](https://web.archive.org/web/20171224182223/http://sqlserverfinebuild.codeplex.com/documentation), but it will be migrated to here as time allows.

Please be patient while the GitHub Wiki is uploaded.  There are 285 pages to review and upload plus about 70 new pages to write before the GitHub Wiki is complete. 

## SQL FineBuild Overview
| Item | Comment |
--- | ---
| | **Introduction** |
| [FineBuild Introduction](FineBuild-Introduction) | Introduction to what SQL FineBuild is about |
| [FineBuild Design Criteria](FineBuild-Design-Criteria) | Principals that guided the SQL FineBuild design |
| [FineBuild Standard Builds](FineBuild-Standard-Builds) | The four Standard Builds available in SQL FineBuild |
| [License and Acknowledgements](License-and-Acknowledgements) | Details of SQL FineBuild Licensing and general acknowledgements |
| [FineBuild Reviews](FineBuild-Reviews) | Links to what some people have said about SQL FineBuild |
| [FineBuild Change History](FineBuild-Change-History) | Summary of changes to SQL FineBuild Releases |
| | **Advanced Features** |
| [FineBuild Special Builds](FineBuild-Special-Builds) | The advanced Special Builds available in SQL FineBuild |
| [SQL Media Folder Names](SQL-Media-Folder-Names) | The best names for SQL FineBuild Media folders |
| [SQL Server Cluster Install](SQL-Server-Cluster-Install) | Install SQL Server as a Cluster |
| [SQL Server Always On Install](SQL-Server-Always-On-Install) | Install SQL Server as an Always On Cluster |
| [Large Scale Deployment Using SQL FineBuild](Large-Scale-Deployment-Using-SQL-FineBuild) | Deploying SQL Server across your organisation |
| [Non-English Versions Of SQL Server](Non-English-Versions-Of-SQL-Server) | Installing non-English versions of SQL Server |
| [Security Compliance](Security-Compliance) | Compliance to common security standards |
| [FineBuild Components Inventory](FineBuild-Components-Inventory) | List of all the SQL FineBuild components |
| [FineBuild Parameter Inventory](FineBuild-Parameter-Inventory) | List of all the SQL FineBuild Parameters |
| [FineBuild Troubleshooting](FineBuild-Troubleshooting) | How to resolve problems with SQL FineBuild |
| | **Best Practice Advice** |
| [Best Practice Guidelines](Best-Practice-Guidelines) | Guidelines for what forms _Best Practice_ |
| [SQL Server Administration](SQL-Server-Administration) | Best Practice for administering SQL Server |
| [SQL Server Accounts](SQL-Server-Accounts) | Recommendations for accounts used with SQL Server |
| [Connection String Stability](Connection-String-Stability) | Maintaining Connection String stability across changes to the SQL Server topography |
| [DBA Password Store](DBA-Password-Store) | A secure place to store passwords used by DBAs |
| [SQL Server Memory Management](SQL-Server-Memory-Management) | Management of memory used by SQL Server components |
| [Group Policy Management](Group-Policy-Management) | Management of Group Policy Objects |
| [SQL Server Certificates](SQL-Server-Certificates) | Configure security Certificates for SQL Server |

[Top](Home)
## Install Preparation 
The following items prepare the server for a SQL FineBuild installation.  All installation activity must be performed while logged on using an account that is a member of the local Administrators group on the server on which SQL Server is being installed.  

When installing on Windows 2008 or above, SQL FineBuild must be run using the Administrator context (i.e. Use _Run as Administrator_ or turn User Access Control off).

| Item | Comment |
--- | ---
| | **FineBuild Preparation** |
| [SQL Media Preparation](SQL-Media-Preparation) | Preparing the SQL install media for SQL FineBuild |
| [SQL FineBuild Execution](SQL-FineBuild-Execution) | Start a SQL FineBuild install |
| | **Server Preparation** |
| [FineBuild Initialisation](FineBuild-Initialisation) | Initialisation of SQL FineBuild |
| [Setup Server Name](Setup-Server-Name) | Server name set to upper case if in mixed case |
| | **Windows Preparation** |
| [Setup Service Timeout](Setup-Service-Timeout) | Service startup timeout adjusted if server is slow |
| [Setup SSRS Service Timeout](Setup-SSRS-Service-Timeout) | Adjust service timeout for SSRS |
| [Setup Power Configuration](Setup-Power-Configuration) | Power Configuration adjusted to Maximum |
| Setup No Defrag | Setup No Drive Defragmentation |
| [Setup Windows Audit](Setup-Windows-Audit) | Setup Windows Audit Options |
| | **Network Preparation** |
| [Setup Firewall Port Exceptions](Setup-Firewall-Port-Exceptions) | Set Firewall Exceptions for SQL Server components |
| Setup Network Adaptors | Rename Network Adaptors to match Cluster Network names |
| Setup Network Bindings | Set correct Network Bindings for Cluster install |
| Setup Network Parameters | Setup Network Adaptor TCP Parameters |
| Setup No TCP NetBIOS | Disable NetBIOS over TCP |
| Setup No TCP Offload | Disable TCP Offload |
| [Setup TLS 1.2](Setup-TLS-1.2) | Enable TLS 1.2 |
| [Setup No SSL v3](Setup-No-SSL-v3) | Disable Secure Sockets Layer v3 |
| | **Account Preparation** |
| [Setup Group Membership](Setup-Group-Membership) | Set membership of Windows Groups |
| [Setup Group Rights](Setup-Group-Rights) | Set Windows Rights and Privileges for Groups |
| [Setup User Rights](Setup-User-Rights) | Set Windows Rights and Privileges for Users |
| [Setup SPNs](Setup-SPNs) | Setup Service Principal Names (SPNs) for Kerberos authentication |
| [Setup No Windows Global Access](Setup-No-Windows-Global-Access) | Disable Windows Global Access to Server |
| | **Volume Preparation** |
| [Setup Volume Labels](Setup-Volume-Labels) | Volume Labels set for all local volumes used by SQL FineBuild |
| [Setup Volume Shares](Setup-Volume-Shares) | Network shares created for all local volumes used by SQL FineBuild |
| [Setup No Drive Indexing](Setup-No-Drive-Indexing) | Disable Contents Indexing for all local volumes used by SQL FineBuild |
| | **Folder Preparation** |
| [Setup SQL Folder Structure](Setup-SQL-Folder-Structure) | Create folders needed for SQL Server installation |
| [Setup System Temp Folder](Setup-System-Temp-Folder) | Change location of System _\Temp_ folder |
| [Setup All Users Temp Folder](Setup-All-Users-Temp-Folder) | Change location of all user _\Temp_ folders |
| [Setup Folder Permissions](Setup-Folder-Permissions) | Set permissions for DBA and SQL service accounts |

[Top](Home)
## SQL Install
The SQL Server install process is split internally into 3 sections.  All tasks in this process are performed by the _FineBuild2InstallSQL_ script.

* [Install SQL Pre Install Tasks](#install-sql-pre-install-tasks) 
* [Install SQL Server](#install-sql-server) 
* [Install SQL Post Install Tasks](#install-sql-post-install-tasks)

[Top](Home)
### Install SQL Pre Install Tasks
The following items are installed because they are pre-requisites for SQL Server

| Item | Comment |
--- | ---
| [Setup Slipstream Install Media](Setup-Slipstream-Install-Media) | Merge SP and CU into install media for SQL 2008 and SQL 2008 R2 |
| [Install Windows 2003 KB925336](Install-Windows-2003-KB925336) | Windows Installer fix for Windows 2003 |
| [Install Windows 2003 KB933789](Install-Windows-2003-KB933789) | Registry permissions fix for Windows 2003 |
| [Install Windows 2003 KB937444](Install-Windows-2003-KB937444) | Filestream compatibility fix for Windows 2003 |
| [Install Windows 2008 KB956250](Install-Windows-2008-KB956250) | Preparation fix for .Net 4 for Windows 2008 |
| Install Windows 2012 R2 KB2919442 | Update 1 Pre-requisite for Windows 2012 R2 |
| Install Windows 2012 R2 KB2919355 | Update 1 for Windows 2012 R2 |
| [Install Windows 2012 R2 KB3090973](Install-Windows-2012-R2-KB3090973) | Windows MSDTC fix for Windows 2012 R2 |
| [Setup MSDTC CID](Setup-MSDTC-CID) | Create new CID (GUID) for local MDTC |
| [Setup MSDTC Network Access](Setup-MSDTC-Network-Access) | Allows MSDTC to be accessed over the network |
| [Setup MSDTC Cluster](Setup-MSDTC-Cluster) | Create MSDTC Cluster(s) for SQL cluster installs |
| Register MSDTC Cluster | Register MSDTC Cluster Resource Name within FineBuild |
| Check MSDTC Cluster Service | Check MSDTC Cluster Service is operational |
| [Install JRE](Install-JRE) | Install Java Runtime Engine |
| [Install .Net 2.0](Install-.Net-2.0) | Install .Net 2.0 for SQL Server 2005 |
| [Install .Net 3.5](Install-.Net-3.5) | Install .Net 3.5 SP1 for all SQL Server versions |
| [Install IIS](Install-IIS) | Install IIS on Windows 2008 and above if needed by other components |
| [Install Windows Installer 4.5](Install-Windows-Installer-4.5) | Install Windows Installer 4.5 for SQL 2008 onwards |
| [Install PowerShell V1](Install-PowerShell-V1) | Install PowerShell V1 for SQL Server 2008 and 2008 R2 |
| [Install PowerShell V2](Install-PowerShell-V2) | Install PowerShell V2 for all SQL Server versions |
| [Install .Net 4.0](Install-.Net-4.0) | Install .Net 4.0 on Windows 2008 and above |
| [Install Windows 2012 KB4019990](Install-Windows-2012-KB4019990) | Missing d3dcompiler update for Windows 2008 R2 and Windows 2012 |
| [Install .Net 4.x](Install-.Net-4.x) | Install .Net 4.x on Windows 2008 and above |
| [Setup Distributed Replay](Setup-Distributed-Replay) | Setup Distributed Replay Utility (DRU) |
| Setup RSAT | Setup Remote Server Administration Tools (RSAT) |
| Setup PoSh Trusted Host | Setup PowerShell Trusted Host to allow PS remote execution |

### Install SQL Server
SQL FineBuild will run one of the Standard Builds listed below:

| Item | Comment |
--- | ---
| [FineBuild Main Instance Server Build](FineBuild-Main-Instance-Server-Build) | The normal build for SQL Server database server machines |
| [FineBuild Additional Named Instance Server Build](FineBuild-Additional-Named-Instance-Server-Build) | Used if an additional SQL Server Named Instance is required on a database server |
| [FineBuild Workstation Build](FineBuild-Workstation-Build) | The normal build for Development Workstations |
| [FineBuild Client Tools Build](FineBuild-Client-Tools-Build) | The normal build for DBA Administration machines |

### Install SQL Post Install Tasks
The following items are performed after the SQL Server install

| Item | Comment |
--- | ---
| [Check SQL Edition Data](Check-SQL-Edition-Data) | Check data for the SQL Server Edition that has been installed |
| [Setup Analytics](Setup-Analytics) | Setup R Services Configuration |
| [Setup SSIS Cluster](Setup-SSIS-Cluster) | Create SSIS cluster |
| [Setup Cluster Bindings](Setup-Cluster-Bindings) | Cluster post-install configuration |

## SQL Fixes Install
The following items are included in the SQL Fixes install.  All tasks in this process are performed by the _FineBuild3InstallFixes_ script.

| Item | Comment |
--- | ---
| [Install SQL Service Pack](Install-SQL-Service-Pack) | Install requested Service Pack if not already included in Slipstream processing | 
| [Install SQL Cumulative Update](Install-SQL-Cumulative-Update) | Install requested Cumulative Update if not already included in Slipstream processing | 
| [Install SNAC Update](Install-SNAC-Update) | Install SQL Server Native Client (SNAC) update |
| [Install SQL Books Online Update](Install-SQL-Books-Online-Update) | Install latest SQL Server Books Online (BOL) update | 
| [Post-Fix Tasks](Post-Fix-Tasks) | Tasks required after fixes have been installed |

[Top](Home)
## Extra Components Install
The following Community and Microsoft components can be optionally be installed by SQL FineBuild.  If you do not want to install a given product, then do not download it.  The extra components are all installed by the _FineBuild4InstallExtras_ script.

Authors of some of the Community components have donation links.  **If you use a component then please pay what it is worth to you.**

| Item | Comment |
--- | ---
| | **Pre-Requisite Components** | 
| [Install SQL PowerShell](Install-SQL-PowerShell) | Install SQL PowerShell Components |
| [Install Visual Studio 2005 Fixes](Install-Visual-Studio-2005-Fixes) | Install VS 2005 Fixes |
| [Install Visual Studio 2010 SP1](Install-Visual-Studio-2010-SP1) | Install VS 2010 SP1 if SQL2012 or SQL2014 is installed |
| [Install Baseline Configuration Analyzer](Install-Baseline-Configuration-Analyzer) | Data collection framework for Best Practice Analyzers |
| [Install Report Viewer](Install-Report-Viewer) | Enables viewing of Reports in .Net applications |
| [Install SQL 2005 Backward Compatibility](Install-SQL-2005-Backward-Compatibility) | Allows legacy DMO applications to run and is a pre-requisite for DTS Designer support |
| Install SQL Compact Edition (SQLCE) | Install SQLCE Embedded Database 4.0 |
| Setup SSMS | Setup SQL 2016 SSMS |
| Install Windows 2012 R2 KB2854082 | Enable Availability Group Listeners for Windows 2008 R2 and Windows 2012 |
| Install Windows 2012 R2 KB2862966 | Cyptography update for Windows 2012 R2 |
| Install Visual C 2010 | Install Visual C 2010 |
| Setup Always On | Setup Always On |
| | **Business Intelligence Components** | 
| [Install SSDT-BI](Install-SSDT-BI) | Install SQL Server Data Tools for BI |
| [Install MDX Studio](Install-MDX-Studio) | Significant extra functionality for developers of MDX queries |
| [Install BIDS Helper](Install-BIDS-Helper) | Adds extensive functionality to developers of SSIS packages using the Business Intelligence Development Studio |
| | **SSIS and DTS Components** | 
| [Install DTS Designer](Install-DTS-Designer) | Provides the ability to create and edit DTS packages in SQL Server 2005, SQL Server 2008 and SQL Server 2008 R2 | 
| [Install DTS Backup 2000](Install-DTS-Backup-2000) | The most effective way of exporting, importing and backing up DTS packages |
| [Install SSIS Dimension Merge SCD](Install-SSIS-Dimension-Merge-SCD) | A major building block within SSIS for implementing the Kimball methodology |
| [Install SSIS Raw File Reader](Install-SSIS-Raw-File-Reader) | Examine the contents of SSIS Raw Files |
| | **Report Services Components** | 
| [Install Taskpad View Report](Install-Taskpad-View-Report) | A report similar to the Taskpad View in SQL Server 2000 |
| [Install Reporting Services Scripter](Install-Reporting-Services-Scripter) | Enables scripting of all Microsoft SQL Server Reporting Services catalogue items |
| [Install Linked Report Generator](Install-Linked-Report-Generator) | Enables automatic generation of linked reports to any number of Reporting Services folders based on a single base report |
| | **SQL Database Components** | 
| [Install SQL Best Practice Analyzer](Install-SQL-Best-Practice-Analyzer) | Allows various aspects of the SQL Server configuration and database configuration to be checked against Microsoft best practice |
| [Install Java DBC Driver](Install-Java-DBC-Driver) | Allows Java applications to access SQL Server |
| [Install OLE Provider for DB2](Install-OLE-Provider-for-DB2) | Allows SQL Server to access DB2 databases |
| [Install SQL Cache Manager](Install-SQL-Cache-Manager) | Allows the DBA to view and manage the SQL Server Plan Cache |
| [Install SQL Internals Viewer](Install-SQL-Internals-Viewer) | Monitoring tool that looks into the SQL Server storage engine and database internals to see how data is physically allocated, organised and stored |
| [Install Master Data Services](Install-Master-Data-Services) | Provides a framework and repository for managing the key reference data of an organisation |
| [Install SQL Performance Dashboard](Install-SQL-Performance-Dashboard) | Provides a number of Custom Reports that assist the management of SQL Server |
| [Install System Views Map](Install-System-Views-Map) | Provides a visual summary of the key system views included in SQL Server and the relationships between them |
| [Install Notification Services](Install-Notification-Services) | Allows real-time analysis of streams of data.  SQLNS is now obsolete and is replaced by StreamInsight |
| [Install StreamInsight](Install-StreamInsight) | Allows real-time analysis of high-volume streams of data |
| [Install Semantic Search](Install-Semantic-Search) | Discover statistically relevant insight through prominent words and similar content in documents stored in Full-Text indexes |
| [Install Data Quality Services](Install-Data-Quality-Services) | Provides a knowledge-driven data cleansing solution |
| [Install Replication Distributor](Install-Replication-Distributor) | Configures the Distribution databases needed when using SQL Server Replication |
| | **SQL Tools Components** | 
| [Install Access Based Enumeration](Install-Access-Based-Enumeration) (ABE) | Prevents users who do not have access to the server from discovering information about shares and other details for the server |
| [Install Extended Events Manager](Install-Extended-Events-Manager) | Simplifies creating and viewing metadata for Extended Events Sessions |
| [Install PDF Reader](Install-PDF-Reader) | Lightweight and stable PDF Reader |
| [Install Process Explorer](Install-Process-Explorer) | Helps troubleshoot failures in SQL Server components, SSIS packages, etc. |
| [Install Process Monitor](Install-Process-Monitor) | An advanced tool that shows real-time file system, registry and thread activity, often vital in troubleshooting problems within executable code |
| [Install RML Utilities](Install-RML-Utilities) | Provides analysis of SQL Server dump information |
| [Install SQL Nexus](Install-SQL-Nexus) | Helps identify the root cause of SQL Server performance issues |
| [Install Troubleshooting Guide](Install-Troubleshooting-Guide) | Provides Microsoft best practice information on troubleshooting problems with SQL Server |
| [Install XML Notepad](Install-XML-Notepad) | Easy way to edit XML files |
| [Install Plan Explorer](Install-Plan-Explorer) | Simplifies the process of understanding SQL Execution Plans |
| [Install Plan Explorer SSMS Addin](Install-Plan-Explorer-SSMS-Addin) | Adds Plan Explorer functionality into SSMS |
| [Install ZoomIt](Install-ZoomIt) | Zoom into a portion of your Windows display |

[Top](Home)
## SQL Server Configuration
The following items perform the best-practice configuration of SQL Server.  The SQL Configuration items are performed by the _FineBuild5ConfigureSQL_ script

| Item | Comment |
--- | ---
| | **Configure SQL Server Services** |
| [Configure COM Security](Configure-COM-Security) | Configure COM security for SSIS |
| [Configure SQL Network Protocols](Configure-SQL-Network-Protocols) | Configure custom ports for SQL Server |
| [Configure Service Account Names](Configure-Service-Account-Names) | Apply Service Accounts not allowed by SQL Server install |
| [Configure SQL Startup Parameters](Configure-SQL-Startup-Parameters) | Add best-practice Flags to SQL Server startup parameters |
| [Configure SQL Service Recovery](Configure-SQL-Service-Recovery) | Set actions to take if a SQL Service fails |
| | **Configure SQL Server Instances** |
| [Configure SQL Server Surface Area](Configure-SQL-Server-Surface-Area) | Set SQL Server surface area using _SP_Configure_ |
| [Configure Errorlog Retention](Configure-Errorlog-Retention) | Increase number of Errorlog files retained |
| [Backup Service Master Key](Backup-Service-Master-Key) | Save a copy of the Service Master Key |
| [Configure Database Mail](Configure-Database-Mail) | Configure Database Mail profile | 
| [Configure SQL Mail](Configure-SQL-Mail) | Configure legacy SQL Mail profile | 
| [Configure SQL Instance Properties](Configure-SQL-Instance-Properties) | Configure SQL Server Instance Properties |
| [Configure SQL Agent Properties](Configure-SQL-Agent-Properties) | Configure SQL Agent Properties |
| [Configure Analysis Services Instance](Configure-Analysis-Services-Instance) | Configure Analysis Services Instance |
| [Configure Integration Services Instance](Configure-Integration-Services-Instance) | Configure Integration Services Instance |
| [Configure Notification Services Instance](Configure-Notification-Services-Instance) | Configure Notification Services Instance |
| [Configure Reporting Services Instance](Configure-Reporting-Services-Instance) | Configure Reporting Services Instance |
| | **Configure Accounts** |
| [Configure Standard Accounts](Configure-Standard-Accounts) | Setup accounts needed within SQL Server |
| [Configure Sysadmin Accounts](Configure-Sysadmin-Accounts) | Setup authorities for sysadmin accounts |
| [Configure DBA Non-Sysadmin Group](Configure-DBA-Non-Sysadmin-Group) | Setup authorities for DBA non-Sysadmin Group |
| [Configure SA Account](Configure-SA-Account) | Disable and optionally rename the _sa_ Account |
| [Configure xp_cmdshell Proxy Account](Configure-xp_cmdshell-Proxy-Account) | Setup the _xp_cmdshell_ Proxy Account |
| [Configure Database Owner Account](Configure-Database-Owner-Account) | Setup low-privilege account to own user databases |
| [Configure User Accounts](Configure-User-Accounts) | Add end-user accounts to SQL Server |
| [Configure Reporting Service Administration Accounts](Configure-Reporting-Service-Administration-Accounts) | Configure Administration Accounts for Reporting Services |
| [Configure Reporting Service Unattended Execution Account](Configure-Reporting-Service-Unattended-Execution-Account) | Setup account for SSRS Unattended report execution |
| [Backup Reporting Service Encryption Keys](Backup-Reporting-Service-Encryption-Keys) | Backup encryption keys used by Reporting Services |
| [Configure Reporting Service IIS Alias](Configure-Reporting-Service-IIS-Alias) | Configure IIS Alias for Reporting Services |
| | **Configure Database Options** |
| Configure msdb Database | Move msdb files to standard locations |
| Configure tempdb Database | Move tempdb files to standard locations and set number of files |
| Configure System Index Enhancements | Additional indexes for System Tables to improve performance |
| Configure Full-Text Options | Set optimum Full-Text Search options |
| | **Configure SQL Server Management** |
| [Configure System DB Management](Configure-System-DB-Management) | Configure routines to help manage SQL Server |
| [Configure DBA Database](Configure-DBA-Database) | Configure database for DBA routines |
| [Configure Management Data Warehouse](Configure-Management-Data-Warehouse) | Collect performance-related data about SQL Server |
| [Configure Policy Based Management](Configure-Policy-Based-Management) | Manage SQL Server according to declared Policies |
| [Configure Generic Maintenance Processes](Configure-Generic-Maintenance-Processes) | Configure backup and other maintenance for all databases |
| Configure Reporting Service Keep Alive | Keep RS alive for immediate use |
| Configure Database Properties | Set standard properties for all databases |
| Configure SQL Agent Job Corrections | Fix SQL Agent jobs set up by Microsoft to cope with a Cluster Install |
| Configure SQL Server Menu Items | Set up Menu items for SQL Server components |
| Configure Old Accounts | Remove Redundant SQL Server Accounts |
| [AutoConfig Processing](AutoConfig-Processing) | Process AutoConfig scripts |

[Top](Home)
## User Profile Configuration
| Item | Comment |
--- | ---
| Configure Books Online Options | Configure BOL Preferences |
| Configure Command Window Options | Configure Windows CMD Preferences |
| Configure SSMS Options | Configure SSMS Preferences |
| Configure Visual Studio Options | Configure Visual Studio Preferences |
| Configure Internet Options | See Reference Manual |
| Configure Windows Options | Configure Windows Preferences |
| Configure 'My Documents' | Configure 'My Documents' location |
| Disable _Install_ Login | See Reference Manual |

[Top](Home)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)