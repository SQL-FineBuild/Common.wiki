| Previous [Cluster IP Address Allocation](Cluster-IP-Address-Allocation) | [SSIS Cluster Guidelines](SSIS-Cluster-Guidelines) Next |
--- | ---

The Windows cluster must be configured with all the disk resources that will be used during the SQL Server Cluster install.  The following disk resources will be used by FineBuild.  The disk resource names will be changed to match the disk volume labels assigned by FineBuild.

It is recommended that you use Cluster Shared Volumes (CSVs) where these are allowed by the Microsoft SQL Install.  You can use CSVs on Windows 2012 and above for SQL Server data, log and backup files, but not for Full Text data.  CSVs are not valid for Analysis Services.

In the table below, the drive letters assigned to the _/Vol..._ parameters for a given cluster must not be the same as the drive letters assigned to a different cluster.  Within a given cluster, a given drive letter can be used multiple times.  For example, the same drive letter can be assigned to both _/VolData:_ and _/VolDataFT:_, but this drive letter must not also be assigned to _/VolDataAS:_.

| Cluster | Vol... parameter | Default label |
--- | --- | ---
| SQL DB | /VolData: | SQL Data |
| | /VolDataFS: | FS vData |
| | /VolDataFT: | FT Data |
| | /VolTemp: | SQL Temp |
| | /VolLog: | SQL Logs |
| | /VolLogTemp: | Temp Logs |
| | /VolBackup: | Backup |
| SQL AS | /VolDataAS: | AS Data |
| | /VolLogAS: | AS Logs |
| | /VolTempAS: | AS Temp |
| | /VolBackupAS: | AS Backup |
| SQL IS | No /Vol... parameters used | |
| MSDTC | /VolDTC: | MSDTC |

The following _/Vol..._ parameters are also used in a SQL Server cluster install, but must be set to use a drive that is not a cluster resource because they must be local to each node:

   /VolProg:
   /VolBPE: 
   /VolTempWin:
Please see [/Vol... Parameters](FineBuild-Run-Time-Parameters#_vol...-parameters) and [Setup Drive Labels](Setup-Drive-Labels) for more details of drive parameters and labels.

The SQL Server client tools will always be installed on the System drive for a cluster install.  This is because:

* The Microsoft SQL Server install process does not allow these files to be placed elsewhere when a node is added to an existing SQL Server cluster.

* It is best practice for all servers in a cluster to use the same file locations.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Cluster IP Address Allocation](Cluster-IP-Address-Allocation) | [Top](Cluster-Disk-Configuration) | [SSIS Cluster Guidelines](SSIS-Cluster-Guidelines) Next |
--- | --- | ---