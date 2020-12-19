| Previous [Setup HTTP Reservation Security](Setup-HTTP-Reservation-Security) | [Manual Configuration](#manual-backup-reporting-service-encryption-keys) | [Setup Reporting Service Administration Accounts](Setup-Reporting-Service-Administration-Accounts) Next |
--- | --- | ---

FineBuild can backup the encryption keys used by Reporting Service.  This applies to both SSRS and PowerBI Server.

Reporting services uses encryption keys to secure credentials and connection information.  A backup should be taken of these keys in case the information is needed for troubleshooting purposes.

## FineBuild Backup Reporting Service Encryption Keys

The Backup Reporting Service Encryption Keys processing relates to Process Id **4RAK**.  If the Reporting Service is installed along with the Report Service database, the Backup Reporting Service Encryption Keys processing will always be performed.

FineBuild also uses the following parameters to help perform the Backup Reporting Service Encryption Keys processing:

| Parameter | Default Value | Description |
--- | --- | ---
| /DirSSQL: | SQLFiles | High level folder for SQL Server files |
| /Instance: | MSSQLSERVER | Name of SQL Instance to be installed |
| /RSExecPassword: | Password for RS Unattended Execution Account |
| /SAPwd: | _none_ | Password for _sa_ account |
| /VolBackup: | _System Drive_ | Drive for SQL Server backup files |

[Top](Backup-Reporting-Service-Encryption-Keys)

----

## Manual Backup Reporting Service Encryption Keys

The following steps show what you would have to do for manual Backup Reporting Service Encryption Keys processing.  FineBuild does all of this work for you automatically.

1) Start Reporting Service Configuration Manager

   This can be done by  navigating to Start Menu -> Microsoft SQL Server -> Configuration Tools -> Reporting Services Configuration Manager

   Click _Connect_ to connect to Reporting Service and then select _Encryption Keys_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/BackupRSMasterKey/RSConnect.png|alt=Start RS Configuration Manager]]

2) Click _Backup_ and enter the following values

   Click _OK_ to make the backup

   | Item | Comment |
   --- | ---
   | File Location (model) | _/VolBackup:_ :\ _/DirSQL:_ \MSSQL. _/Instance:_ .Backup.SystemDataBackup.RSEncryptionKey.snk |
   | File Location (example) | I:\SQLFiles\MSSQL.MSSQLSERVER.Backup.SystemDataBackup.RSEncryptionKey.snk |
   | Password | Use the _/RSExecPassword:_ value if supplied, otherwise use the _/SAPwd:_ value |
   | Confirm Password | repeat value |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/BackupRSMasterKey/BackupKey.png|alt=Backup Key]]

3) Click _Exit_ to close Reporting Service Configuration Manager

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ReportServiceExtras/BackupRSMasterKey/SaveConfig.png|alt=Close]]
 
[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup HTTP Reservation Security](Setup-HTTP-Reservation-Security) | [Top](Backup-Reporting-Service-Encryption-Keys) | [Setup Reporting Service Administration Accounts](Setup-Reporting-Service-Administration-Accounts) Next |
--- | --- | ---