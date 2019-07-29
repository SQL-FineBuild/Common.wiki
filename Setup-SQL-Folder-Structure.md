| Previous [Setup No Drive Indexing](Setup-No-Drive-Indexing) | [Manual Install](#manual-setup-sql-folder-structure-processing) | [Setup System Temp Folder](Setup-System-Temp-Folder) Next |
--- | --- | ---

FineBuild can setup the folder structure needed for SQL Server.

The folders described below will be created.  Permissions will be added later during Setup Folder Permissions processing.  The [SQL Naming Standards](SQL-Naming-Standards) give an explanation of the folder names that are used.

## FineBuild SQL Folder Structure Processing

Processing of SQL Folder Structure relates to Process Id **1G** in the _FineBuild1Preparation_ script, and is always performed.

SQL FineBuild will create the folders that are needed for the build you are performing.  

All of the examples show the /Vol...parameter used to specify the drive letter.  You can use whatever drive letters, shares, etc that are convenient at your site.  Please see [Vol Parameters](FineBuild-Run-Time-Parameters#vol-parameters) for more details.

* [Main Instance Server Build Folders](#main-instance-server-build-folders)
* [Additional Named Instance Server Build Folders](#additional-named-instance-server-build-folders)
* [Workstation Build Folders](#workstation-build-folders)
* [Client Tools Only Build Folders](#client-tools-only-build-folders)

[Top](Setup-SQL-Folder-Structure)

----
## Manual Setup SQL Folder Structure Processing

The following steps show what you would have to do to setup SQL Folder Structure manually.  FineBuild does all of this work for you automatically.

### Main Instance Server Build Folders

The following folders will be created for SQL Server database engine if a [Main Instance Server Build](Main-Instance-Server-Build) is being performed.

| /Vol... | High Level Folder | Sub-Folder |
--- | --- | ---
| /VolProg:E | E:\Program Files | |
| /VolDataFT:F | F:\SQLFiles | MSSQL.MSSQLSERVER.FTData |
| /VolBackup:I | I:\SQLFiles | MSSQL.MSSQLSERVER.Backup\AdHocBackup |
| | | MSSQL.MSSQLSERVER.Backup\SystemDataBackup |
| | | MSSQL.MSSQLSERVER.Backup\Data |
| | | MSSQL.MSSQLSERVER.Backup\Log |
| | | MSSQL.MSSQLSERVER.Backup\Reports |
| /VolLog:J | J:\SQLFiles | MSSQL.MSSQLSERVER.Log |
| /VolData:K | K:\SQLFiles | MSSQL.MSSQLSERVER.Data\msdb |
| /VolTemp:T | T:\SQLFiles | MSSQL.MSSQLSERVER.Data\tempdb |

The following folders will be created for Analysis Services if a [Main Instance Server Build](Main-Instance-Server-Build) is being performed.

| /Vol... | High Level Folder | Sub-Folder |
--- | --- | ---
| /VolBackupAS:I | I:\SQLFiles | MSAS.MSSQLSERVER.Backup\AdHocBackup |
| /VolLogAS:J | J:\SQLFiles | MSAS.MSSQLSERVER.Log |
| /VolDataAS:K | K:\SQLFiles | MSAS.MSSQLSERVER.Data |

The following folders will be created for Reporting Services if a [Main Instance Server Build](Main-Instance-Server-Build) is being performed.

| /Vol... | High Level Folder | Sub-Folder |
--- | --- | ---
| /VolData:K | K:\SQLFiles | MSSQL.MSSQLSERVER.Data\ReportServer |
| /VolTemp:T | T:\SQLFiles | MSSQL.MSSQLSERVER.Data\ ReportServerTempDB |

[Top](Setup-SQL-Folder-Structure)

### Additional Named Instance Server Build Folders

The following folders will be created for SQL Server database engine if an [Additional Named Instance Server Build](Additional-Named-Instance-Server-Build) is being performed.  In the table below, use the instance name (e.g. HR) in place of _name_.

| /Vol... | High Level Folder | Sub-Folder |
--- | --- | ---
| /VolDataFT:F | F:\SQLFiles | MSSQL._name_.FTData |
| /VolBackup:I | I:\SQLFiles | MSSQL._name_.Backup\AdHocBackup |
| | | MSSQL._name_.Backup\SystemDataBackup |
| | | MSSQL._name_.Backup\Data |
| | | MSSQL._name_.Backup\Log |
| | | MSSQL._name_.Backup\Reports |
| /VolLog:J | J:\SQLFiles | MSSQL._name_.Log |
| /VolData:K | K:\SQLFiles | MSSQL._name_.Data\msdb |
| /VolTemp:T | T:\SQLFiles | MSSQL._name_.Data\tempdb |

[Top](Setup-SQL-Folder-Structure)

### Workstation Build Folders

The folders described at both [Main Instance Server Build Folders](#main-instance-server-build-folders) and [Client Tools Only Build Folders](#client-tools-only-build-folders) should be created, but with all folders normally placed on the System drive.

[Top](Setup-SQL-Folder-Structure)

### Client Tools Only Build Folders

The following folders will be created if a [Client Tools Only Build](Client-Tools-Only-Build) is being performed.

| /Vol... | High Level Folder | Sub-Folder |
--- | --- | ---
| /VolDBA:E | E:\DBAFiles | SQL Server Management Studio\Custom Reports |
| | | Scripts |
| | | Servers |

[Top](Setup-SQL-Folder-Structure)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup No Drive Indexing](Setup-No-Drive-Indexing) | [Top](Setup-SQL-Folder-Structure) | [Setup System Temp Folder](Setup-System-Temp-Folder) Next |
--- | --- | ---