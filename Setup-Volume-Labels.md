| Previous [Setup No Windows Global Access](Setup-No-Windows-Global-Access) | [Manual Install](#manual-setup-volume-labels-processing) | [Setup Volume Shares](Setup-Volume-Shares) Next |
--- | --- | ---

FineBuild can set up the labels of local volumes needed for SQL Server.

FineBuild sets up volume labels to make it easier for the DBA to see what type of data is intended to be stored on each volume.  The names used for the volume labels are also used to [Setup Volume Shares](Setup-Volume-Shares) and to setup cluster storage volume names.

## FineBuild Volume Labels Processing

Processing of Volume Labels relates to Process Id **1FA** in the _FineBuild1Preparation_ script, and is always performed automatically.

FineBuild uses the following parameters to help configure Volume Labels:

| Volume Param | Default |  Label Param | Default | Usage |
--- | --- | --- | --- | ---
| /VolSys: | System Drive | LabSys | System | Will always be the Windows System Drive |
| /VolDTC: | (none) | LabDTC | MSDTC | DTC Cluster files (Only relevant for cluster install) |
| /VolProg: | _VolSys_ | LabProg | Programs | SQL Server program files |
| /VolBackup: | _VolProg_ | LabBackup | Backup | Database backup files |
| /VolBackupAS | _VolBackup_ | LabBackupAS | AS Backup | SQL AS database backup files |
| /VolBPE: | _VolProg_ | LabBPE | BPE | SQL Bufferpool Extension File |
| /VolData: | _VolProg_ | LabData | SQL Data | SQL DB database data (MDF) files |
| /VolDataAS: | _VolData_ | LabDataAS | AS Data | SQL AS database data files |
| /VolDataFS: | _VolData_ | LabDataFS | FS Data | SQL Server Filestream files |
| /VolDataFT: | _VolData_ | LabDataFT | FT Data | SQL Server Full Text files |
| /VolSysDB: | _VolData_ | LabSysDB | SQL SysDB | System DB Files |
| /VolLog: | _VolData_ | LabLog | SQL Log | SQL DB database log (LDF) files |
| /VolLogAS: | _VolLog_ | LabLogAS | AS Log | SQL AS database log files |
| /VolLogTemp: | _VolLog_ | LabLogTemp | Temp Log | SQL tempdb log files |
| /VolTemp: | _VolData_ | LabLog | SQL Temp | SQL tempdb data files |
| /VolTempAS: | _VolTemp_ | LabTempAS | AS Temp | AS temporary files |
| /VolTempWin: | _VolProg_ | LabTempWin | Temp | Windows \Temp folder |
| /VolDBA: | _VolProg_ | LabDBA | DBA Misc | DBA Miscellaneous files |

In order to maintain compatibility with older versions of SQL FineBuild,  _/Drv..._ can be used in place of _/Vol..._.

The values of the /Lab... parameters above will be given a suffix when required in order to uniquely identify them when compared to similar values.

* If a list of drive letters is supplied for the _/VolData:_ parameter, the label for each of these drives will be suffixed with the drive letter
* If a Named Instance is installed, the label for each drive associated with the instance will be suffixed with the instance name

If a drive is supplied for more than one /Vol... parameter, then the first label that is applied will be retained.

Examples of the labels used are given below:

| Vol Parameter | SQL Instance | Drive Letter | Volume Label |
--- | --- | --- | ---
| /VolData:JK | MSSQLSERVER | J: | SQL DataJ | 
| | | K: | SQL DataK |
| /VolLogAS:F | HR | F: | AS Log-HR |
| /VolDBA:D | HR | D: | DBA Misc |

[Top](Setup-Volume-Labels)

----
## Manual Setup Volume Labels Processing

The following steps show what you would have to do to setup Volume Labels manually.  FineBuild does all of this work for you automatically.

Set up the following volume labels.  

1) Right-click on each local volume and select _Properties_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/VolumePreparation/SetupVolumeLabels/Properties.png|alt=Properties]]

2) Set the volume label as shown in the table above.  

   Ensure the _Compress drive..._ and _Allow Indexing Service..._ checkboxes are clear, then click _OK_ to save the new volume label. 

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/VolumePreparation/SetupVolumeLabels/SetLabel.png|alt=Set Label]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup No Windows Global Access](Setup-No-Windows-Global-Access) | [Top](Setup-Volume-Labels) | [Setup Volume Shares](Setup-Volume-Shares) Next |
--- | --- | ---