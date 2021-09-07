| Previous [SQL IS Parameters](SQL-IS-Parameters) | [FineBuild Run Time Parameters](FineBuild-Run-Time-Parameters) Next |
--- | ---

The parameters that are useful for installing Microsoft and Community Tools are given below.  The parameters cover both the basic install and the provisioning that can be performed by SQL FineBuild.

If you are happy that the default value for a given parameter is right for your organisation then you do not need to provide that parameter.

When you run SQL FineBuild you should always provide a _/AdminPassword:_ parameter giving your own password in order to log on automatically after a reboot.

## Index

The parameters are divided into the following sections:

* [Analysis Services Tools](#analysis-services-tools)
* [Legacy Tools](#legacy-tools)
* [SQL Server Tools](#sql-server-tools)
* [Windows Tools](#windows-tools)

---
## Analysis Services Tools

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupMDXStudio: | Yes | Setup MDX Studio |

---
## Legacy Tools

The following tools are not designed to work with SQL 2012 or above and should be considered as legacy tools.  They should not be included in new installations.

| Parameter | Default | Comment |
--- | --- | --- 
| | | **Integration Services Tools** |
| /SetupDimensionSCD: | Yes | Setup Slowly Changing Dimemsion SSIS routine |
| /SetupDTSDesigner: | Yes | (SQL2008 R2 and below) Setup legacy DTS Designer |
| /SetupDTSBackup: | Yes | (SQL2008 R2 and below) Setup legacy DTS Backup routine |
| /SetupRawReader: | Yes | Install SSIS Raw File Reader |
| | | **Report Service Legacy Tools** |
| /SetupRptTaskPad: | Yes | Install Task Pad Report |
| /SetupRSLinkGen: | Yes | Install RS Link Generator |
| /SetupRSScripter: | Yes | Install RS Scripter |
| | | **SQL Server Legacy Tools** |
| /SetupBPAnalyzer: | Yes | Setup Buffer Pool Analyzer |
| /SetupCacheManager: | Yes | Setup SQL Cache Manager |
| /SetupIntViewer: | Yes | Setup SQL Server Internals Viewer |
| /SetupRMLTools: | Yes | Install RML Tools |
| | | **Windows Legacy Tools** |
| /SetupABE: | Yes | Setup Access-Based Enumeration of folders |
| /SetupTrouble: | Yes | Install Troubleshooting Guide |
| /SetupXEvents: | Yes | Install Extended Events Viewer |

---
## SQL Server Tools

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupBOL: | Yes | Setup Books Online (BOL) |
| /SetupPlanExplorer: | Yes | Install Plan Explorer |
| /SetupSSMS: | Yes | Install SQL Server Management Studio |

---
## Windows Tools

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupJRE: | No | Setup Java Runtime Environment |
| /SetupMBCA: | (none) | Setup Microsoft Baseline Configuration Analyzer (MBCA) |
| /SetupPDFReader: | Yes | Install PDF Reader |
| /SetupProcExp: | Yes | Install Process Explorer |
| /SetupProcMon: | Yes | Install Process Monitor |

---

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [SQL IS Parameters](SQL-IS-Parameters) | [Top](Tools-Parameters) | [FineBuild Run Time Parameters](FineBuild-Run-Time-Parameters) Next |
--- | --- | ---