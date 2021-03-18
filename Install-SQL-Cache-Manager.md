| Previous [Install OLE Provider for DB2](Install-OLE-Provider-for-DB2) | [Manual Install](#manual-sql-cache-manager-install) | [Install SQL Internals Viewer](Install-SQL-Internals-Viewer) Next |
--- | --- | ---

FineBuild can install and configure the SQL Cache Manager as part of the SQL Server install process.

**SQL Cache Manager** is written by Blake Pell.  It was originally chosen to be included in FineBuild because it allows the DBA to view and manage the SQL Server Plan Cache.  However, it has not been maintained for a number of years and cannot be installed on SQL2012 or above.

| Item | Location |
--- | ---
| SQL Cache Manager home page | https://web.archive.org/web/20200724130731/https://archive.codeplex.com/?p=sqlservercache |
| SQL Cache Manager download | https://web.archive.org/web/20210315172806/https://codeplexarchive.blob.core.windows.net/archive/projects/sqlservercache/sqlservercache.zip |

After downloading from the web archive site, the following additional steps are needed to make the install media available:

1) Browse the SQLServerCache.zip file

2) Navigate to the _\releases\1_ folder

3) Copy the _31801e2b-e4ae-47b0-a01c-f0f7dcd3db61_ file to the _\Additional Components_ folder

4) Rename the _31801e2b-e4ae-47b0-a01c-f0f7dcd3db61_ file to _SQLServerCacheManagerInstallation1_0_0_4.zip_

SQL Cache Manager can only be installed on SQL Server 2005, SQL Server 2008 and SQL Server 2008 R2.

## FineBuild SQL Cache Manager Install

Automated silent installation of SQL Cache Manager is performed by Process Id **4SD** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupCacheManager: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupCacheManager: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupCacheManager: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupCacheManager: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupCacheManager: | N/A | N/A | N/A |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupCacheManager: | Yes | Yes | Yes |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupCacheManager: | Yes | Yes | Yes |
|         | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupCacheManager: | Yes | Yes | Yes |
|         | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstCacheManager:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install SQL Cache Manager:

| Parameter |  Default Value | Description |
--- | --- | ---
| /CacheManagerzip: | SQLServerCacheManagerInstallation1_0_0_4.zip | Name of file holding SQL Cache Manager install media |

The SQL Cache Manager will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:

   ```/SetupSQLTools:Yes ```

The FineBuild install for SQL Cache Manager includes the following:

* Perform a [SQL Cache Manager install](#sql-cache-manager-install)
* [Setup Cache Manager Menu Item](#setup-menu-item)

After the install is complete, see the [First Time of Use](#first-time-of-use) note

[Top](Install-SQL-Cache-Manager)

----

## Manual SQL Cache Manager Install

The following steps show what you would have to do to install the SQL Cache Manager manually.  FineBuild does all of this work for you automatically.

### SQL Cache Manager Install

1) Navigate to the _Additional Components_ folder

   Right-click on _SQLServerCacheManagerInstallation1_0_0_4.zip_ and select _Properties_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager Explorer.png|alt=Explorer]]

2) Click on _Unblock_ if this button is present

   Then click on _OK_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager Unblock.png|alt=Unblock]]

3) Right-click on _SQLServerCacheManagerInstallation1_0_0_4.zip_

   Select _Extract All_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager Extract.png|alt=Extract]]

4) The Welcome window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager Welcome.png|alt=Welcome]]

5) Set the extract folder to _C:\Program Files\SQLCacheManager_

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager Location.png|alt=Install Location]]

6) Ensure _Show extracted files_ is checked

   Click _Finish_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager Complete.png|alt=Complete]]

### Setup Menu Item

Add a menu item for SQL Cache Manager to the Microsoft SQL Server _Performance Tools_ menu, so that all tools for SQL Server are found in one place.

1) Right-click on _setup.exe_

   Select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager MenuCopy.png|alt=Copy Menu]]

2) Navigate to the _Performance Tools_ menu

   Select _Paste Shortcut_

   | Platform | Location |
   --- | ---
   | Windows 2003 and below | C:\Documents and Settings\All Users\Start Menu\Programs\Microsoft SQL Server 2008\Performance Tools |
   | Windows 2008 and above | C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Microsoft SQL Server 2008\Performance Tools |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager MenuPaste.png|alt=Paste Menu]]

3) Right-click on Shortcut to setup and select _Rename_

   Rename the shortcut to _SQL Cache Manager_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager MenuRename.png|alt=Rename Menu]]

### First Time of Use

The SQL Cache Manager Application is packaged as a OneClick package.  This means that each person who uses it will receive a message on the first time they use it.

1) Click _Install_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/SQLCacheManager/CacheManager FirstTime.png|alt=Firat Use]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install OLE Provider for DB2](Install-OLE-Provider-for-DB2) | [Top](Install-SQL-Cache-Manager) | [Install SQL Internals Viewer](Install-SQL-Internals-Viewer) Next |
--- | --- | ---