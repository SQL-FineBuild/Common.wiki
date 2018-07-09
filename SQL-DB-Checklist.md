| Previous [Install Checklists](Install-Checklists) | [SQL AS Checklist](SQL-AS-Checklist) Next |
--- | ---

# NOTE
This page is still in draft.  There are a number of other parameters you should consider as shown in the [FineBuild Parameter 

Inventory](FineBuild-Parameter-Inventory).

The parameters that are useful for a SQL DB Install are given below.  The parameters cover both the basic install and the 

provisioning that can be performed by SQL FineBuild.

If you are happy that the default value for a given parameter is right for your organisation then you do not need to provide that 

parameter.

When you run SQL FineBuild you should always provide a /AdminPassword: parameter giving your own password in order to log on 

automatically after a reboot.

The parameters are divided into the following sections:

| Item | Comment |
--- | ---
| [Basic Install](#basic-install) | Parameters that can be used to do a basic SQL DB Install |
| [Cluster Install](#cluster-install) | Parameters that can be added for a SQL Cluster Install |
| [Always On Provisioning](#always-on-provisioning) | Parameters that can be added to provision Always On |
| [SQL Agent Provisioning](#sql-agent-provisioning) | Parameters that can be added to provision SQL Agent |
| [Account Provisioning](#account-provisioning) | Parameters that can be added to provision Always On |
| [Database Mail Provisioning](#database-mail-provisioning) | Parameters that can be added to provision Database Mail |
| [Database Maintenance Provisioning](#database-maintenance-provisioning) | Parameters that can be added to provision Database 

Maintenance |
| [Distributed Transaction Coordinator Provisioning](#distributed-transaction-coordinator-provisioning) | Parameters that can be 

added to provision MSDTC |
| [Minor Services Provisioning](#minor-services-provisioning) | Parameters that can be added to provision various minor services |

## Basic Install

The table below shows the parameters that are most commonly used with a SQL DB Install

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupSQLDB: | No | Set to YES to install SQL Database Engine |
| /Instance: | MSSQLSERVER | Name of SQL Instance to install |
| /saPwd: | (none) |  Provide your password for the _sa_ account |
| /SecurityMode: | (none) | Security Mode of SQL Server |
| /SqlSvcAccount: | (none) | Name of SQL DB Service Account |
| /SqlSvcPassword: | (none) | Password for SQL DB Service Account |
| /AgtSvcAccount: | (none) | Name of SQL Agent Service Account |
| /AgtSvcPassword: | (none) | Password for SQL Agent Service Account |
| /SqlTempdbFileCount: | (calculated) | Number of files for tempdb |
| /SqlTempdbFileSize: | 200 MB | Size of tempdb data files |
| /SqlTempdbLogFileSize: | 50 MB | Size of tempdb log file |

You should also consider the [Vol Parameters](FineBuild-Run-Time-Parameters#vol-parameters)

The table below shows the parameters that can normally be left at their default values for a SQL DB Install

| Parameter | Default | Comment |
--- | --- | --- 
| /AuditLevel: | 2 | Level of autiding within SQL Server |
| /CollationSQL: | Latin1_General_CI_AS | Collation setting for SQL DB Engine |
| /DirSQL: | MSSQL | Folder name to hold SQL Server database files, etc |
| /DisableNetworkProtocols: | 0 | (SQL2005 Only) Code to disable various network protocols |
| /ErrorReporting: | 0 | Automatically report errors back to Microsoft |
| /FileStreamLevel: | 2 | Level of Filestream provisioning |
| /FileStreamShareName: | FS(instance) | Share Name for Filestream |
| /LabBackup: | Backup | Volume Label to be applied to Backup Volume |
| /LabData: | SQL Data | Volume Label to be applied to SQL Data Volume |
| /LabDataFS: | FS Data | Volume Label to be applied to SQL FileStream Volume |
| /LabDataFT: | FT Data | Volume Label to be applied to SQL Full Text Volume |
| /LabLog: | SQL Log | Volume Label to be applied to SQL Log Volume |
| /LabLogTemp: | Temp Log | Volume Label to be applied to SQL tempdb Log Volume |
| /LabPrefix: | (none) | Prefix to be added to all Volume labels |
| /LabSysDB: | SQL SysDB | Volume Label to be applied to SQL System Databases Volume |
| /LabTemp: | SQL Temp | Volume Label to be applied to SQL tempdb data Volume |
| /MaxDop: | (calculated) | Maximum Degree of Parallelism (based on number of Processors) |
| /NPEnabled: | 1 | (SQL2008 and above) Named Pipes Protocol enabled |
| /NTAuthAccount: | Network Service | (Windows 2008 R2 and below) Default Service Account name |
| /NumTF: | 20 | Number of Trace Flag (/TFnn:) parameters to search for |
| /RoleDBANonSA: | DBA_NonAdmin | DBA Non-Sysadmin System Role name |
| /spConfigureCLREnabled: | 1 | Enable CLR |
| /spConfigureCostThreshold: | 20 | Cost Threshold fopr Parallelism |
| /spConfigureMaxServerMemory: | (calculated) | Maximum memory for SQL Server |
| /spConfigureOptimizeForAdHocWorkloads: | 1 | Enable Optimize for Ad-Hoc Workloads |
| /spConfigureRemoteAdminConnections: | 1 | Enable Remote Management of SQL Server |
| /spConfigureRemoteProcTrans: | 0 | Enable MSDTC support for Remote Procedure execution |
| /saName: | sa | New name of sa account |
| /SetupFT: | Yes | Configure SQL Server Full Text support |
| /SetupGovernor: | (none) | Setup Resource Governor |
| /SQLSysadminAccounts: | (none) | Additional SQL _sysadmin_ Accounts |
| /SQLOperator: | SQL Alerts | Default Operator name for Alert notification |
| /SPLevel: | (see text) | Desired Service Pack Level.  Varies dependent on SQL Version |
| /SPCULevel: | (see text) | Desired Cumulative Update Level.  Varies dependent on SQL Version, but not relevant for SQL 2012 and 

above |
| /SQLProgDir: | Microsoft SQL Server | High-level folder name for SQL Server programs |
| /SQMReporting: | 0 | ??? |
| /TCPEnabled: | 1 | Enable TCP Protocol |
| /TCPPort: | 1433 | Port for SQL Server |
| /TCPPortDAC: | 1434 | Port for SQL Server DAC |
| /PathSQLSP: | ..\Service Packs | Path to Service Packs folder |
| /BrowserSvcAccount: | (none) | Name of SQL Browser Service Account |
| /BrowserSvcPassword: | (none) | Password for SQL Browser Service Account |

[Top](SQL-DB-Checklist)

## Cluster Install

This section shows the parameters you need to add to the basic install in order to install a SQL Server Cluster.  These parameters 

are only valid if you are installing on to a Windows Cluster.

For the _...Suffix:_ parameters, an additional character is added to the end of the name to identify the Instance of the cluster.  

This means that in order to use the default values the Windows Cluster name must be 12 characters or less.

The table below shows the parameters that are most commonly used with a SQL Server Cluster Install.  You should also see [Distributed 

Transaction Coordinator Provisioning](#distributed-transaction-coordinator-provisioning)

| Parameter | Default | Comment |
--- | --- | ---
| /SetupSQLDBCluster: | No | Set to YES to install a SQL Server DB Engine Cluster |
| /SetupAPCluster: | No | Enforce Active/Passive cluster configuration |

The following parameters are mandatory for SQL2005 but not required for more recent versions:
| Parameter | Default | Comment |
--- | --- | ---
| /AgtClusterGroup: | (none) | Local Group holding SQL Agent Service Accounts |
| /SQLClusterGroup: | (none) | Local Group holding SQL DB Service Accounts |

The table below shows the parameters that can normally be left at their default values for a SQL Server Cluster Install

| Parameter | Default | Comment |
--- | --- | ---
| /AgtDomainGroup: | (none) | (SQL2008 and above) Local Group holding SQL Agent Service Accounts (Optional) |
| /ClusterNameSQL: | (calculated) | Name of SQL DB Cluster |
| /ClusterNameAO: | (calculated) | Name of Always On Cluster |
| /ClusterNameFS: | (calculated) | Name of File Server Cluster |
| /ClusAOIPSuffix: | (calculated) | TCP final octet for AO Cluster address |
| /ClusDBIPSuffix: | (calculated) | TCP final octet for SQL DB Cluster address |
| /ClusterTCP: | IPv4 | Default type of IP address to use for SQL DB Cluster |
| /ClusAOSuffix: | AO | Suffix added to Windows Cluster Name to form the Always On Cluster Name |
| /ClusDBSuffix: | DB | Suffix added to Windows Cluster Name to form the DB Engine Cluster Name |
| /ConfirmIPDependencyChange: | 0 | Prompt for IP Dependency Change for Distributed Clusters |
| /LabDataFT: | FT Data | Volume Label to be applied to SQL Full Text Volume |
| /NetNameSource: | CLUSTER | Source of names to be assigned to Network Adaptors |
| /PreferredOwner: | (none) | Preferred Server to own Cluster Roles |
| /SetupClusterShares: | No | Setup Shares for Cluster Volumes |
| /SQLDomainGroup: | (none) | (SQL2008 and above) Local Group holding SQL DB Service Accounts (Optional) |

[Top](SQL-DB-Checklist)

## Always On Provisioning

This section shows the parameters you need to add to the basic install in order to provision for Always On.  These parameters are 

only valid if you are installing on to a Windows Cluster.

| Parameter | Default | Comment |
--- | --- | ---
| /SetupAlwaysOn: | No | Setup Always On |
| /SetupAODB: | No | Add databases to Availability Group |
| /EncryptAO: | AES | Encryption algorithm for Always On communications |
| /ClusAOSuffix: | AO | Suffix added to Windows Cluster Name to form the Always On Cluster Name |
| /TCPPortAO: | 5022 | Port for Always On communication |
| /ClusterNameAO: | (calculated) | Name of Always On Cluster |
| /ClusAOIPSuffix: | (calculated) | TCP final octet for AO Cluster address |

[Top](SQL-DB-Checklist)

## SQL Agent Provisioning

This section shows the parameters you can add to the Basic Install in order to provision SQL Agent. 

| Parameter | Default | Comment |
--- | --- | --- 
| /AgentJobHistory: | 500 | Number of history records to be kept for a given SQL Agent Job |
| /AgentMaxHistory: | 20000 | Maximum number of Job History records to be kept |
| /NumErrorLogs: | 30 | Number of SQL Server Errorlogs to be retained |

[Top](SQL-DB-Checklist)

## Account Provisioning

| Parameter | Default | Comment |
--- | --- | ---
| /GroupDBA: | (none) | Name of DBA _sysadmin_ group |
| /GroupDBANonSA: | (none) | Name of DBA non _sysadmin_ group |
| /NumLogins: | 20 | Number of accounts to search for |
| /SetupCmdShell: | No | Setup xp_cmdshell Proxy Account |
| /CmdShellAccount: | (none) | Name of xp_Cmdshell Proxy Account |
| /CmdShellPassword: | (none) | Password for xp_Cmdshell Proxy Account |
| /SQLSysadminAccounts: | (none) | Additional SQL _sysadmin_ Accounts |

[Top](SQL-DB-Checklist) 

## Database Mail Provisioning

This section shows the parameters you need to add to the basic install in order to provision for Database Mail.

| Parameter | Default | Comment |
--- | --- | ---
| /DBMailProfile: | Public DB Mail | Name of default public DB Mail profile |
| /MailServer: | (none) | Mail Server Name or Alias |
| /SetupDBMail: | Yes | Setup Database Mail |

[Top](SQL-DB-Checklist) 

## Database Maintenance Provisioning

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupDBAManagement: | Yes | Setup basic DBA management routines |
| /SetupDBOpts: | Yes | Setup FineBuild Standard Database Options |
| /SetupGenMaint: | Yes | Setup advanced generic database maintenance |
| /BackupStart: | 21:00:00 | Time Database Full Backups will start |
| /BackupRetain: | 23 | Number of hours a Full or Differential Backup will be retained |
| /BackupLogFreq: | 60 | Number of minutes between Database Log Backups |
| /BackupLogRetain: | 24 | Number of hours a Log Backup will be retained |
| /DBA_DB: | DBA_Data | Database name to hold DBA routines |
| /DBAEmail: | (none) | Email Address for DBA Alert Messages |
| /DBOwner: | DBOwner | Name of default Database Owner account |
| /DirDBA: | DBA Files | Folder name to hold DBA files |
| /JobCategory: | Database Maintenance | Name of Job Category for Database Maintenance jobs |
| /LabDBA: | DBA Misc | Volume Label to be applied to DBA Files Volume |

[Top](SQL-DB-Checklist)

## Distributed Transaction Coordinator Provisioning

Distributed Transaction Coordinator items are normally only relevant for a Cluster Install

| Parameter | Default | Comment |
--- | --- | ---
| /SetupDTCCID: | Yes | Setup new CID for MSDTC |
| /SetupDTCCluster: | (none) | Setup MSDTC Cluster |
| /SetupDTCNetAccess: | No | Setup MSDTC Network Access |
| /DTCMultiInstance: | Yes | Create a dedicated MSDTC Cluster for each SQL DB Instance Cluster |
| /TCPPortDTC | 13300 | Port for DTC communication |
| /ClusDTCIPSuffix: | (calculated) | TCP final octet for DTC Cluster address |

[Top](SQL-DB-Checklist)

## Minor Services Provisioning

This section shows the parameters you can add to the basic install in order to provision for the items below:

1. Distributed Replay Provisioning

   | Parameter | Default | Comment |
   --- | --- | --- 
   | /SetupDRUCLT: | Yes | Setup Distributed Replay Client |
   | /SetupDRUCtlr: | (none) | Setup Distributed Replay Controller |
   | /CltSvcAccount: | (none) | Name of Distributed Replay Client Service Account |
   | /CltSvcPassword: | (none) | Password for Distributed Replay Client Service Account |
   | /CtlrSvcAccount: | (none) | Name of Distributed Replay Controller Service Account |
   | /CtlrSvcPassword: | (none) | Password for Distributed Replay Controller Service Account |

1. Buffer Pool Extension

   | Parameter | Default | Comment |
   --- | --- | ---
   | /SetupBPE: | No | Setup Buffer Pool Extension |
   | /BPEFile: | 100 GB | Size of BPE File |

1. Data Quality and Master Data Services Provisioning

   | Parameter | Default | Comment |
   --- | --- | ---
   | /SetupDQ: | (none) | Setup Data Quality Services |
   | /SetupDQC: | (Yes | Setup Data Quality Controller |
   | /SetupMDS: | (none) | Setup Master Data Services (MDS) |
   | /MDSDB: | MDSData | Name of Master Data Services database |
   | /MDSPort: | 5091 | Port for Master Data Services Web Site |
   | /MSDSite: | MDS | Name of MDS Web Site |
   | /DQPassword: | (saPwd) | Password for Data Quality Services |

1. External Services

   | Parameter | Default | Comment |
   --- | --- | ---
   | /SetupAnalytics: | (none) | Setup External Services |
   | /SetupPython: | (none) | Install Python Services |
   | /SetupRServer: | (none) | Install R Services |
   | /SQLSharedMR: | Yes | Configure R Services to be shared with SQL Server |
   | /ExtSvcAccount: | (none) | Name of External Services Service Account |
   | /ExtSvcPassword: | (none) | Password for External Services Service Account |

1. Management Data Warehouse

   | Parameter | Default | Comment |
   --- | --- | ---
   | /SetupManagementDW: | (none) | Setup Management Data Warehouse |
   | /ManagementDW: | ManagementDW | Database name for Management Data Warehouse |

1. PolyBase Provisioning

   | Parameter | Default | Comment |
   --- | --- | ---
   | /SetupPolyBase: | (none) | Install PolyBase |
   | /PBPortRange: | 16450-16460 | PolyBase Port Range |
   | /PBScaleout: | True | Enable Scaleout for PolyBase |

1. Replication Provisioning

   | Parameter | Default | Comment |
   --- | --- | ---
   | /SetupDistributor: | No | Setup SL Server Replication |
   | /DistributorDatabase: | Distribution | Name of Replication Distribution database |
   | /DistributorPassword: | (saPwd) | Password for Replication Distribution |

## Special Situations

* [Non-English Versions Of SQL Server](Non-English-Versions-Of-SQL-Server) - please refer to the link for details of the parameters 

you need

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Checklists](Install-Checklists) | [Top](SQL-DB-Checklist) | [SQL AS Checklist](SQL-AS-Checklist) Next |
--- | --- | ---