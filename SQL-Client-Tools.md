| Previous [Development, Test and Production Environments](Development,-Test-and-Production-Environments) | [SQL Administration Server](SQL-Administration-Server) Next |
--- | ---

## SQL Client Tools Overview

SQL Server provides a number of client tools that can be used to manage and administer SQL Server instances.  A large number of community and commercial third-party tools are also available.  Most Database Administrators (DBAs) find they need to use some tools beyond those supplied by Microsoft if they are to do their job in the most cost-effective manner.

The Best Practice for managing SQL Server is that all administration activty is performed from a dedicated [SQL Administration Server](SQL-Administration-Server).  The Administration Server should host all required client tools, but should not host any user databases.

SQL FineBuild can install all the tools needed for an Administration Server by using the [Client Tools Only Build](Client-Tools-Only-Build).

By default, SQL FineBuild will not install client tools when performing a [Main Instance Server Build](Main-Instance-Server-Build) or an [Additional Named Instance Server Build](Additional-Named-Instance-Server-Build), but client tools can be installed with these builds by adding the parameter _/SetupSQLTools:Yes_.  However, if the install is being done on a Windows Core server, the client tools install is always blocked.

Client tools are installed by default for a [Workstation Build](Workstation-Build).  This is because a workstation build is more likely to be used by application developers who need the client components, while a server build is more likely to be used in a managed environment that has a dedicated administration server.

## SQL Client Tools Install

* If the value of _/SetupSQLTools:_ is set to NO

  The install of the following components will be blocked, as these are classed as client components

* If the value of _/SetupSQLTools:_ is set to YES

  The install of each tool is controlled by the parameter given for the tool

  In addition to the list of tools shown below, SQL FineBuild will also install any components found in the [AutoConfig Processing](AutoConfig-Processing) _\SQLTools_ sub-folder

| Item | Parameter |
--- | ---
| SQL Server Management Studio (SSMS) | /SetupSSMS: |
| [Install SQL Books Online Update](Install-SQL-Books-Online-Update) (BOL) | /SetupBOL: |
| Business Intelligence Design Studio (BIDS) | /SetupBIDS: |
| [Install Baseline Configuration Analyzer](Install-Baseline-Configuration-Analyzer) | /SetupMBCA: |
| [Install Report Viewer](Install-Report-Viewer) | /SetupReportViewer : |
| [Install MDX Studio](Install-MDX-Studio) | /SetupMDXStudio: |
| [Install BIDS Helper](Install-BIDS-Helper) | /SetupBIDSHelper:  |
| [Install DTS Designer](Install-DTS-Designer) | /SetupDTSDesigner: |
| [Install DTS Backup 2000](Install-DTS-Backup-2000) | /SetupDTSBackup: |
| [Install SSIS Raw File Reader](Install-SSIS-Raw-File-Reader) | /SetupRawReader: |
| [Install Taskpad View Report](Install-Taskpad-View-Report) | /SetupRptTaskpad: |
| [Install Reporting Services Scripter](Install-Reporting-Services-Scripter) | /SetupRSScripter: |
| [Install Linked Report Generator](Install-Linked-Report-Generator) | /SetupRSLinkGen: |
| [Install SQL Best Practice Analyzer](Install-SQL-Best-Practice-Analyzer) | /SetupBPAnalyzer: |
| [Install SQL Cache Manager](Install-SQL-Cache-Manager) | /SetupCacheManager: |
| [Install SQL Internals Viewer](Install-SQL-Internals-Viewer) | /SetupIntViewer: |
| [Install SQL Performance Dashboard](Install-SQL-Performance-Dashboard) | /SetupPerfDash: |
| Install SSDT | /SetupSSDT: |
| [Install SSDT-BI](Install-SSDT-BI) | /SetupSSDTBI: |
| [Install System Views Map](Install-System-Views-Map) | /SetupSystemViews: |
| [Install Extended Events Manager](Install-Extended-Events-Manager) | /SetupXEvents: |
| [Install PDF Reader](Install-PDF-Reader) | /SetupPDFReader: |
| [Install RML Utilities](Install-RML-Utilities) | /SetupRMLTools: |
| [Install SQL Nexus](Install-SQL-Nexus) | /SetupSQLNexus: |
| [Install Troubleshooting Guide](Install-Troubleshooting-Guide) | /SetupTrouble: |
| [Install XML Notepad](Install-XML-Notepad) | /SetupXMLNotepad: |
| [Install Plan Explorer](Install-Plan-Explorer) | /SetupPlanExplorer: |
| [Install Plan Explorer SSMS Addin](Install-Plan-Explorer-SSMS-Addin) | /SetupPlanExpAddin: |
| [Install ZoomIt](Install-ZoomIt) | /SetupZoomIt: |

The installation of the following components is not affected by the setting of InstSQLTools.  These components are used for troubleshooting and need to be run on the server that has a problem.  If it is desired to not install the components below, then the relevant parameter must be supplied and set to _NO_ at run time.

| Item | Parameter |
--- | ---
| [Install Process Explorer](Install-Process-Explorer) | /SetupProcExp: |
| [Install Process Monitor](Install-Process-Monitor) | /SetupProcMon: |

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Development, Test and Production Environments](Development,-Test-and-Production-Environments) | [Top](SQL-Client-Tools) | [SQL Administration Server](SQL-Administration-Server) Next |
--- | --- | ---