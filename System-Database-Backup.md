This process will take a copy of critical system databases.  If there is ever a corruption of these databases the copy saved in this process provides a route for recovery that can get SQL Server working again quickly.  

This process will take a copy of the _master_, _mssqlsystemresource_ and _distmdl_ databases.  The _model_ and _msdb_ databases are not included in this backup because they are more easy to recover.  

If either the master or mssqlsystemresource databases have to be recovered, both database should be recovered.  It is important that the internal version number of these two databases always matches.  If you do have to recover the master database from this backup, you will need a manual process to add back into the master database any changes (such as SQL Logins) that were added to master after the backup was taken.

This process is performed automatically by SQL FineBuild.  The steps below show what steps are performed.

1) Stop SQL Server using the appropriate command from the table below:

   | Type of SQL Server install | Command |
   --- | ---
   | SQL Server not clustered, default instance | NET STOP MSSQLSERVER |
   | SQL Server not clustered, named instance | NET STOP MSSQL$_name_ |
   | SQL Server is clustered | CLUSTER _ClusterName_ GROUP _SQLClusterGroup_ /OFF |

2) Copy the files listed to the destination system database backup folder

   The destination folder is at _drive_:\SQLFiles\MSSQL.MSSQLSERVER.Backup\SystemDataBackup

   The _distmdl_ may not exist for all SQL Server installations

   | Folder | File |
   --- | ---
   | _drive_:\MSSQL\MSSQLSERVER\data | master.mdf<br/>mssqlsystemresource.mdf<br/>distmdl.mdf |
   |  _drive_:\MSSQL\MSSQLSERVER\log | mastlog.ldf<br/>mssqlsystemresource.ldf<br/>distmdl.ldf |

3) Start SQL Server using the appropriate command from the table below:

   | Type of SQL Server install | Command |
   --- | ---
   | SQL Server not clustered, default instance | NET START MSSQLSERVER |
   | SQL Server not clustered, named instance | NET START MSSQL$_name_ |
   | SQL Server is clustered | CLUSTER _ClusterName_ GROUP _SQLClusterGroup_ /ON |

**Use the Browser BACK button to return to the parent process**

[Top](System-Data-Backup)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)