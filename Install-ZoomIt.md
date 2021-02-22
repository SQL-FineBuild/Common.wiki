| Previous [Install Plan Explorer](Install-Plan-Explorer) | [Manual Install](#manual-zoomit-install) | [SQL Configuration](Home#SQLConfiguration) Next |
--- | --- | ---

Finebuild can install and configure ZoomIt as part of the SQL Server install process.

**ZoomIt** was originally produced by Sysinternals, now part of Microsoft.  It allows zooming of a highlighted portion of the Windows Desktop, and was chosen to be included in FineBuild to help with troubleshooting or presentations.

| Item | Location |
--- | ---
| ZoomIt home page | https://docs.microsoft.com/en-gb/sysinternals/downloads/zoomit |
| ZoomIt download | https://download.sysinternals.com/files/ZoomIt.zip |

## FineBuild ZoomIt Install
Automated silent installation of ZoomIt is performed by Process Id **4TL** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupZoomIt: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstZoomIt:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install ZoomIt:

| Parameter | Default Value | Description |
--- | --- | ---
| /ZoomItexe: | ZoomIt.exe | Name of ZoomIt program file |
| /ZoomItZip: | ZoomIt.zip | Name of file holding ZoomIt install media |

ZoomIt cannot be installed by FineBuild on a Windows Core operating system because it is supplied in zip file format.

ZoomIt will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
  /SetupSQLTools:Yes
```

The FineBuild install for ZoomIt includes the following:

* [ZoomIt Install](#zoomit-install)
* [Setup ZoomIt Menu Item](#setup-zoomit-menu-item)

[Top](Install-ZoomIt)

----

## Manual ZoomIt Install
The following steps show what you would have to do to install ZoomIt manually.  FineBuild does all of this work for you automatically.

### ZoomIt Install
1) Navigate to _C:\Program Files_

   Create a subfolder _ZoomIt_

2) Navigate to the _Additional Components_ folder

   Double-click on _ZoomIt.zip_, then highlight all files, right-click and select _Copy_

3) Paste the ZoomIt files into _C:\Program Files\ZoomIt_

### Setup ZoomIt Menu Item
This will create a menu entry for ZoomIt in the _Administrative Tools_ menu.

1) Right-click on _ZoomIt.exe_

   Select _Copy_

2) Open the All Users _Administrative Tools_ menu folder

   Click on _Start_, right-click on _Administrative Tools_ and select _Open_

3) Right-click within the Administrative Tools folder

   Select _Paste Shortcut_

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install Plan Explorer](Install-Plan-Explorer) | [Top](Install-ZoomIt) | [SQL Configuration](Home#SQLConfiguration) Next |
--- | --- | ---