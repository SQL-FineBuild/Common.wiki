| Previous [FineBuild Setup Parameters](FineBuild-Setup-Parameters) | [FineBuild Troubleshooting](FineBuild-Troubleshooting) Next |
--- | ---

This page lists the parameters that may be required when running SQL FineBuild.

This list is divided into three sections:

[Common Run Time Parameters](#common-run-time-parameters)

[/Vol... Parameters](#_vol...-parameters)

[Less Frequent Run Time Parameters](#less-frequent-run-time-parameters)

## Common Run Time Parameters
It is normal for some of the parameters below to be required:

| Parameter | Usage |
--- | ---
| /AGTSVCAccount: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /AGTSVCPassword: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /ASSVCAccount: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /ASSVCPassword: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /ClusterTCP: | See [Cluster IP Address Allocation](Cluster-IP-Address-Allocation) |
| /CmdShellAccount: | See [Configure xp_cmdshell Proxy Account](Configure-xp_cmdshell-Proxy-Account) |
| /CmdShellPassword: | See [Configure xp_cmdshell Proxy Account](Configure-xp_cmdshell-Proxy-Account) |
| /Debug: | Turns on debug facilities. Default: NO |
| /GroupDBA: | Windows group for DBAs with Sysadmin access.  Default: GBGGDBAS01 |
| /GroupDBANonSA: | Windows group for DBAs who do not have Sysadmin access.  Default: GBGGDBAN01 |
| /IAcceptLicenseTerms | The use of this parameter means you accept the license conditions of FineBuild and the license conditions of all products installed by FineBuild. |
| /Instance: | SQL Server instance name.  Default: MSSQLSERVER |
| /ISSVCAccount: | [SQL Service Accounts](SQL-Service-Accounts) |
| /ISSVCPassword: | [SQL Service Accounts](SQL-Service-Accounts) |
| /ManagementServer: | See [Configure Management Data Warehouse](Configure-Management-Data-Warehouse) |
| /PID: | PID for the SQL Server edition being installed |
| /Restart: | Process Id to restart at after a failure.  /Restart:Yes will restart at point of failure |
| /RSEMail: | Sending Email Address for SSRS Reports |
| /RSSVCAccount: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /RSSVCPassword: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /SAPwd: | Password for the _sa_ account |
| /SQLEmail: | Sending Email Address for SQL DBMail |
| /SQLSVCAccount: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /SQLSVCPassword: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /SqlTempdbFileCount: | Number of files for tempdb |
| /SqlTempdbFileSize: | Size of each tempdb Data File |
| /SqlTempdbLogFileSize: | Size of tempdb Log File |
| /SSISPassword: | Password for SSIS Catalog DB |
| /Type: | Type of SQL FineBuild build.  Can be _Client_, _Full_, _FullProg_, _Workstation_, _Fix_ |
| /UseFreeSSMS: | Use Free Standalone SSMS for SQL2014 or below |

[Top](FineBuild-Run-Time-Parameters)
## /Vol... Parameters
The /Vol... parameters are used to describe the volumes to be used in the SQL Server install process.  Each of the standard builds (Server, Workstation, Client) has its own list of _Vol..._ keywords that can be included in any of the _BuildServer_, _BuildWorkstation_ or _BuildClient_ nodes in the _Config_ file, or specified as run-time parameters.  The same volume can be used in multiple _Vol..._ keywords, but SQL Server performance can be maximised spreading the expected I-O load across as many volumes as possible.

The /Vol... parameters use a system of inherited default values.  This both allows the minimum number of these parameters to be supplied, and provides full flexibility in assigning the volumes which are to be used.  The table below shows the full list of _/Vol..._ parameters, along with their inheritance tree and description.

In order to maintain compatibility with older versions of SQL FineBuild, the parameter syntax _/Drvxxx_ (eg /DrvSys) can also be used.

In the table below, a single volume should be given for each parameter used, except where noted otherwise.  If a given /Vol... parameter is not supplied, it will take the value of the first volume given to its parent parameter in the hierarchy.  This means that if no _/Vol..._ parameters are supplied, all files will be installed on to the Windows System volume.

| Parameter | Default | Usage |
--- | --- | ---
| /VolSys: | System Drive | Will always be the Windows System Drive |
| /VolProg: | _VolSys_ | SQL Server program files |
| /VolBackup: | _VolProg_ | Database backup files |
| /VolBackupAS | _VolBackup_ | SQL AS database backup files |
| /VolData: | _VolProg_ | SQL DB database data (MDF) files.  See Note 1 |
| /VolDataAS: | _VolData_ | SQL AS database data files |
| /VolDataFS: | _VolData_ | SQL Server Filestream files |
| /VolDataFT: | _VolData_ | SQL Server Full Text files |
| /VolSysDB: | _VolData_ | System DB Files |
| /VolLog: | _VolData_ | SQL DB database log (LDF) files |
| /VolLogAS: | _VolLog_ | SQL AS database log files |
| /VolLogTemp: | _VolLog_ | SQL tempdb log files |
| /VolTemp: | _VolData_ | SQL tempdb data files.  See Note 1 |
| /VolTempAS: | _VolTemp_ | AS temporary files |
| /VolBPE: | _VolTemp_ | SQL Bufferpool Extension File |
| /VolDBA: | _VolProg_ | DBA Miscellaneous files |
| /VolDTC: | (none) | DTC Cluster files (Only relevant for cluster install) |
| /VolDRU: | _VolDBA_ | Distributed Replay files |
| /VolTempWin: | _VolProg_ | Windows \Temp folder |

Note 1: Multiple values can be given for these parameters where Drive Letters or CSVs are used.  Multiple CSVs must be separated by a comma, but this is optional where Drive Letters are used (e.g. /VolData:K,J or /VolData:KJ) 

The value that can be given to a /Vol... parameter will depend on the version of SQL Server that is being installed.  SQL FineBuild supports all of the following types of volumes in the install process, but will fail if a volume type is specified that is not valid for the SQL Server version (e.g. SQL Server 2005 cannot be installed to a Network Share)

Volume types should not be mixed for a given parameter, but different parameters can specify different volume types.

| Volume Type | Comment |
--- | ---
| Drive Letter | Windows drive letters.  Specify individual letters, without the **:** suffix |
| CSV | Cluster Shared Volume.  Specify the full path to the required folder |
| Share | Network Share.  Specify the share name and any required path |
| URL | URL.  Specify the URL name only |

[Top](FineBuild-Run-Time-Parameters)
## Less Frequent Run Time Parameters
The parameters in the list below are not often required.

| Parameter | Usage |
--- | ---
| /Action: | See [SQL Server Cluster Install](SQL-Server-Cluster-Install) |
| /AgtDomainGroup: | See BOL for details |
| /AGTSVCStartupType: | See BOL for details.  Default: Automatic |
| /ASDomainGroup: | See BOL for details |
| /BrowserSVCAccount: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /BrowserSVCPassword: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /CatalogServer: | Server\Instance name where RS Catalog is found. Default: current instance |
| /CltSVCAccount: | See [Setup Distributed Replay](Setup-Distributed-Replay) |
| /CltSVCPassword: | See [Setup Distributed Replay](Setup-Distributed-Replay) |
| /CltStartupType: | See [Setup Distributed Replay](Setup-Distributed-Replay) |
| /ClusASIPSuffix: | See [Cluster IP Address Allocation](Cluster-IP-Address-Allocation) |
| /ClusDBIPSuffix: | See [Cluster IP Address Allocation](Cluster-IP-Address-Allocation) |
| /ClusDTCIPSuffix: | See [Cluster IP Address Allocation](Cluster-IP-Address-Allocation) |
| /ClusterPassive: | See Service Pack documentation for details |
| /Config: | Name of FineBuild Configuration file.  Default: SQL....Config.xml |
| /CtlrSVCAccount: | See [Setup Distributed Replay](Setup-Distributed-Replay) |
| /CtlrSVCPassword: | See [Setup Distributed Replay](Setup-Distributed-Replay) |
| /CtlrStartuptype: | See [Setup Distributed Replay](Setup-Distributed-Replay) |
| /DBAEmail: | Email address for the SQL Alerts mailbox. Default: GroupDBA value |
| /DistributorPassword: | See [Install Replication Distributor](Install-Replication-Distributor) |
| /DrvSizex: | Minimum size required for drive x.  Value may be given in MB, GB or TB. E.G. /DrvSizeG:500MB |
| /DrvSpacex: | Minimum free space required for drive x.  Value may be given in MB, GB or TB. E.G. /DrvSpaceJ:50GB |
| /ENU: | See BOL for details |
| /FailoverClusterRollOwnership: | See BOL for details |
| /FarmAccount: | See BOL for details |
| /FarmPassword: | See BOL for details |
| /FarmAdminIPort: | See BOL for details |
| /FileStreamShareName: | See BOL for details.  Default: FS_instancename_ |
| /FTSVCAccount: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /FTSVCPassword: | See [SQL Service Accounts](SQL-Service-Accounts) |
| /FTUpgradeOption: | See BOL for details |
| /LabelPrefix: | Prefix to add to Volume Labels |
| /Mailserver: | See [Configure Database Mail](Configure-Database-Mail) |
| /MaxDop: | See [Configure SQL Instance Advanced Properties](Configure-SQL-Instance-Advanced-Properties) |
| /MDWAccount: | See [Configure Management Data Warehouse](Configure-Management-Data-Warehouse) |
| /MDWPassword: | See [Configure Management Data Warehouse](Configure-Management-Data-Warehouse) |
| /NetNameSource: | Switch to base Network Names on existing Cluster or Server names |
| /Passphrase: | See BOL for details |
| /PathAddComp: | See [SQL Media Alternative Folder Names](SQL-Media-Alternative-Folder-Names) |
| /PathSQLMedia: | See [SQL Media Alternative Folder Names](SQL-Media-Alternative-Folder-Names) |
| /PathSQLSP: | See [SQL Media Alternative Folder Names](SQL-Media-Alternative-Folder-Names) |
| /PreferredOwner: | See [SQL FineBuild Cluster Overview](SQL-FineBuild-Cluster-Overview) |
| /Role: | See BOL for details |
| /RSExecAccount: | See [Configure Reporting Services Unattended Execution Account](Configure-Reporting-Services-Unattended-Execution-Account) |
| /RSExecPassword: | See [Configure Reporting Services Unattended Execution Account](Configure-Reporting-Services-Unattended-Execution-Account) |
| /RSUpgradeDatabaseAccount: | See BOL for details |
| /RSUpgradeDatabasePassword: | See BOL for details |
| /saName: | See [Configure SA Account](Configure-SA-Account) |
| /SecurityMode: | See [Configure SQL Instance Security Properties](Configure-SQL-Instance-Security-Properties) |
| /SPLevel: | Service Pack to be installed.  Default: Most recent SP at time of FineBuild release |
| /SPCULevel: | Cumulative Update to be installed.  Default: Most recent CU at time of FineBuild release |
| /SQLDomainGroup: | See BOL for details |
| /SQLTempdbFileCount: | Number of data files for tempdb |
| /SSISRetention: | Number of days to retain information in SSISDB |
| /StopAt: | Process Id to force a stop.  Normally only used for debugging |
| /UserLogin01: | to /UserLogin99: see [Configure User Accounts](Configure-User-Accounts) |
| /UserPassword01: | to /UserPassword99: see [Configure User Accounts](Configure-User-Accounts) |
| /UseSysDB: | See BOL for details |
| /Validate: | Controls FineBuild validation.  Use a value of NO to suppress validation |
| /WinLogin01: | to /WinLogin99: see [Configure User Accounts](Configure-User-Accounts) |
| /X86: | See BOL for details.  Also required by FineBuild for SQL 2005 when installing x86 media on a 64-bit server |

[Top](FineBuild-Run-Time-Parameters)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [FineBuild Setup Parameters](FineBuild-Setup-Parameters) | [Top](FineBuild-Run-Time-Parameters) | [FineBuild Troubleshooting](FineBuild-Troubleshooting) Next |
--- | --- | ---