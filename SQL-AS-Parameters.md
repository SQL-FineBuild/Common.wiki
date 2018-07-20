| Previous [SQL DB Parameters](SQL-DB-Parameters) | SQL RS Parameters Next |
--- | ---

# NOTE
This page is still in draft.  There are a number of other parameters you should consider as shown in the [FineBuild Parameter Inventory](FineBuild-Parameter-Inventory).

The parameters that are useful for a SQL Analysis Services Install are given below.  The parameters cover both the basic install and the provisioning that can be performed by SQL FineBuild.

If you are happy that the default value for a given parameter is right for your organisation then you do not need to provide that parameter.

When you run SQL FineBuild you should always provide a /AdminPassword: parameter giving your own password in order to log on automatically after a reboot.

The parameters are divided into the following sections:

| Item | Comment |
--- | ---
| [Basic Install](#basic-install) | Parameters that can be used to do a basic Analysis Services Install |
| [Cluster Install](#cluster-install) | Parameters that can be added for an Analysis Services Cluster Install |
| [SSAS Farm](#ssas-farm) | Parameters that can be added to provision Always On |
| [Account Provisioning](#always-on-provisioning) | Parameters that can be added to provision Accounts |

## Basic Install

The table below shows the parameters that are most commonly used with an Analysis Services Install

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupSQLAS: | No | Set to YES to install Analysis Services |
| /AsSvcAccount: | (none) | Name of Analysis Services Service Account |
| /AsSvcPassword: | (none) | Password for Analysis Services Service Account |

You should also consider the [Vol Parameters](FineBuild-Run-Time-Parameters#vol-parameters)

The table below shows the parameters that can normally be left at their default values for an Analysis Services Install

| Parameter | Default | Comment |
--- | --- | --- 
| /ASProviderMSOlap | 1 | Enable MS OLAP provider to run in-process |
| /ASServerMode: | MultiDimensional | (SQL2012 and above) Storage mode for Analysis Services |
| /ASCollation: | Latin1_General_SI_AS | Collation setting for Analysis Services |
| /DirSQL: | MSSQL | Folder name to hold Analysis Server database files, etc |
| /LabBackupAS: | AS Backup | Volume Label to be applied to AS Backup Volume |
| /LabDataAS: | AS Data | Volume Label to be applied to AS Data Volume |
| /LabLogAS: | AS Log | Volume Label to be applied to AS Log Volume |
| /LabPrefix: | (none) | Prefix to be added to all Volume labels |
| /LabTempAS: | AS Temp | Volume Label to be applied to AS Temporary Files Volume |
| /SetupOLAP: | Yes | Configure SSAS Instance |
| /SetupOLAPAPI: | Yes | Configure SSAS WMI API  |
| /ASSysadminAccounts: | (none) | Additional SSAS _sysadmin_ Accounts |
| /TCPPortAS: | 2383 | Port for Analysis Services |
| /ASSvcStartupType: | Manual | (SQL2008 and above) Analysis Services service startup type |
| /ASAutoStart: | 0 | (SQL2005 only) Analysis Services service startup type |

## Cluster Install

This section shows the parameters you can add to the Basic Install in order to install an Analysis Services Cluster.  These parameters are only valid if you are installing on to a Windows Cluster.

| Parameter | Default | Comment |
--- | --- | ---
| /SetupSQLASCluster: | No | Set to YES to install a SQL Server Analysis Services Cluster |
| /ClusterTCP: | IPv4 | Default type of IP address to use for SQL AS Cluster |
| /ClusASSuffix: | AS | Suffix added to Windows Cluster Name to form the AS Cluster Name |
| /ClusASIPSuffix: | (calculated) | TCP final octet for AS Cluster address |

## SSAS Farm

| Parameter | Default | Comment |
--- | --- | ---
| /FarmAccount: | (none) | Account to join SSAS Farm |
| /FarmPassword: | (none) | Password for account to join SSAS Farm |
| /FarmAdminIPort: | (none) | Administration Port for SSAS Farm |

## Account Provisioning

| Parameter | Default | Comment |
--- | --- | ---

## Special Situations

* [Non-English Versions Of SQL Server](Non-English-Versions-Of-SQL-Server) - please refer to the link for details of the parameters you need

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [SQL DB Parameters](SQL-DB-Parameters) | [Top](SQL-AS-Parameters) | SQL RS Parameters Next |
--- | --- | ---