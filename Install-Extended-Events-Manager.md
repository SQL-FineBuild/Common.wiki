| Previous [Install Access Based Enumeration](Install-Access-Based-Enumeration) | [Manual Install](#manual-extended-events-manager-install) | [Install PDF Reader](Install-PDF-Reader) Next |
--- | --- | ---

Finebuild can install and configure Extended Events Manager as part of the SQL Server install process.  If you do not want to include Extended Events Manager in your FineBuild install, then do not download it.

**Extended Events Manager** was produced by Jonathan Kehayias et al.  SQL Server Extended Events are a powerful way of troubleshooting problems with SQL Server 2008 and above. Extended Events Manager was chosen to be included in FineBuild because it simplifies creating and viewing metadata for Extended Events Sessions in SQL Server.  

Extended Events Manager is no longer supported and is suitable only for SQL 2008 and SQL 2008R2.  SSMS v17 and above include Extended Evants facilities and should be used in preference to this component.

| Item | Location |
--- | ---
| Extended Events Manager home page | https://web.archive.org/web/20201216101729/https://archive.codeplex.com/?p=extendedeventmanager |
| Extended Events Manager download | https://web.archive.org/web/20210318092542/https://codeplexarchive.blob.core.windows.net/archive/projects/ExtendedEventManager/ExtendedEventManager.zip |
| Extended Events introduction | https://www.sqlteam.com/articles/introduction-to-sql-server-2008-extended-events |
| Extended Events tutorial | https://www.sqlteam.com/article/advanced-sql-server-2008-extended-events-with-examples |

After downloading from the web archive site, the following additional steps are needed to make the install media available:

1) Browse the ExtendedEventsManager.zip file

2) Navigate to the _ExtendedEventsManager.zip\releases\17_ folder

3) Copy the _1bb1a2ec-36ae-431a-acb9-de3555e09e69_ file to the _\Additional Components_ folder

4) Rename the _1bb1a2ec-36ae-431a-acb9-de3555e09e69_ file to _Extended Events SSMS Addin Setup.msi_

Extended Events Manager can only be installed on SQL Server 2008 and SQL Server 2008 R2.

## FineBuild Extended Events Manager Install

Automated silent installation of Extended Events Manager is performed by Process Id **4TB** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupXEvents: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupXEvents: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupXEvents: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupXEvents: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupXEvents: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupXEvents: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupXEvents: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupXEvents: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstXEvents:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install Extended Events Manager:

| Parameter | Default Value | Description |
--- | --- | ---
| /XEventsmsi: | Extended Events SSMS Addin Setup.msi | Name of Extended Events Manager install file |

Extended Events Manager will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
  /SetupSQLTools:Yes
```
The FineBuild install for Extended Events Manager includes the following:

* Perform a [Extended Events Manager install](#extended-events-manager-install)

Following the install, it is suggested you perform the [First Use Tip](#first-use-tip)

[Top](Install-Extended-Events-Manager)

----

## Manual Extended Events Manager Install

The following steps show what you would have to do to install Extended Events Manager manually.  FineBuild does all of this work for you automatically.

### Extended Events Manager Install

1) Navigate to the _Additional Components_ folder

   Double-click on _Extended_Events_SSMS_Addin_Setup.msi_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ExtendedEventsManager/XEvents Explorer.png|alt=Explorer]]

2) The Welcome window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ExtendedEventsManager/XEvents Welcome.png|alt=Welcome]]

3) The Select Installation Folder window is displayed

   Click on _Everyone_, then click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ExtendedEventsManager/XEvents Location.png|alt=Install Location]]

4) The Confirm Installation window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ExtendedEventsManager/XEvents Ready.png|alt=Ready to Install]]

5) After the installation has completed, the Installation Complete window is displayed

   Click _Close_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ExtendedEventsManager/XEvents Complete.png|alt=Complete]]

### First Use Tip

Extended Events Manager will start automatically when you start SQL Server Management Studio.  

1) The first time Extended Events Manager is used:

   Right-click in the Title bar and select _Tabbed Document_.  This will improve the visual integration with SSMS

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/ToolsExtras/ExtendedEventsManager/XEvents FirstUse.png|alt=First Use Tip]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Access Based Enumeration](Install-Access-Based-Enumeration) | [Top](Install-Extended-Events-Manager) | [Install PDF Reader](Install-PDF-Reader) Next |
--- | --- | ---