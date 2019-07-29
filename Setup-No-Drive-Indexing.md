| Previous [Setup Volume Shares](Setup-Volume-Shares) | [Manual Install](#manualmsetup-no-drive-indexing-processing) | [Setup SQL Folder Structure](Setup-SQL-Folder-Structure) Next |
--- | --- | ---

FineBuild can disable indexing of drive contents.

The indexing of drive contents can speed up the process of finding a file.  However, it is very rare that files will need to be searched on a database server, and the processing time taken by Windows to maintain the drive index would be better used to process end-user database queries.

It is therefore recommended that drive contents indexing is disabled for database servers.

## FineBuild No Drive Indexing Processing

Processing of No Drive Indexing relates to Process Id **1FA** in the _FineBuild1Preparation_ script, and is controlled by the parameter below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupNoDriveIndex: | Yes | No | No |
| SQL2017 | /SetupNoDriveIndex: | Yes | No | No |
| SQL2016 | /SetupNoDriveIndex: | Yes | No | No |
| SQL2014 | /SetupNoDriveIndex: | Yes | No | No |
| SQL2012 | /SetupNoDriveIndex: | Yes | No | No |
| SQL2008R2 | /SetupShares: | Yes | Yes | Yes |
| SQL2008 | /SetupNoDriveIndex: | Yes | No | No |
| SQL2005 | /SetupNoDriveIndex: | Yes | No | No |

SQL FineBuild will start a CMD window to apply the attribute changes needed to disable drive indexing.  This process may take a few minutes to complete.  If you open the CMD window you will see each file name as it is processed, and some files may not have their index attribute changed due to lack of permissions.  This behaviour is normal, and the disable drive indexing process will eventually complete.

[Top](Setup-No-Drive-Indexing)

----

## Manual Setup No Drive Indexing Processing

The following steps show what you would have to do to setup No Drive Indexing manually.  FineBuild does all of this work for you automatically.

1) Right-click on each drive letter and select _Properties_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/VolumePreparation/SetupNoDriveIndex/Properties.png|alt=Properties]]

2) Unless you are installing Express Edition, clear the checkbox _Allow Indexing Service…_ and click on _Apply_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/VolumePreparation/SetupNoDriveIndex/SetNoIndex.png|alt=Set No Indexing]]

3) Click on _OK_ to confirm disabling content indexing

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/VolumePreparation/SetupNoDriveIndex/Confirm.png|alt=Confirm]]

4) If you get a message similar to that shown below, click _Ignore All_

   A CMD window will open showing the progress of changing the attributes.  A number of files will show as _Access Denied_ but these can be ignored

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/VolumePreparation/SetupNoDriveIndex/AttrError.png|alt=Access Error]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup Volume Shares](Setup-Volume-Shares) | [Top](Setup-No-Drive-Indexing) | [Setup SQL Folder Structure](Setup-SQL-Folder-Structure) Next |
--- | --- | ---