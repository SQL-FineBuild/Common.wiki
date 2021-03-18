| Previous [Install SSIS Dimension Merge SCD](Install-SSIS-Dimension-Merge-SCD) | [Manual Install](#manual-ssis-raw-file-reader-install) | [Configure Reporting Services Instance)](Configure-Reporting-Services-Instance) Next |
--- | --- | ---

FineBuild can install and configure the SSIS Raw File Reader as part of the SQL Server install process.  If you do not want to include SSIS Raw File Reader in your FineBuild install, then do not download it.

**SSIS Raw File Reader** was written by Simon Sabin, a former SQL Server MVP.  Data being processed by SSIS is passed between components using what are known as SSIS Raw Files.  The SSIS product does not provide any functionality to examine the contents of Raw Files, which can be a problem during troubleshooting.  The SSIS Raw File Reader was chosen to be included in FineBuild because it provides this missing functionality.

SSIS Raw File Reader is no longer supported and the download is no longer available.  The functionality previously provided by SSIS Raw File Reader is available in SSMS for SQL Server 2012 and above.

| Item | Location |
--- | ---
| SSIS Raw File Reader home page | https://web.archive.org/web/20070609183203/https://sqlblogcasts.com/files/folders/ssis_tools/entry1528.aspx |
| SSIS Raw File Reader download | The download for SSIS Raw File Reader is no longer available |
| SSIS Raw File Reader tutorial | https://www.simple-talk.com/sql/ssis/how-to-read-raw-files-in-ssis/ |

SSIS Raw File Reader is not required for SQL Server 2012 or above.

## FineBuild SSIS Raw File Reader Install

Automated silent installation of SSIS Raw File Reader is performed by Process Id **4ID** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupRawReader: | N/A | N/A | N/A |
| SQL2017 | /SetupRawReader: | N/A | N/A | N/A |
| SQL2016 | /SetupRawReader: | N/A | N/A | N/A |
| SQL2014 | /SetupRawReader: | N/A | N/A | N/A |
| SQL2012 | /SetupRawReader: | N/A | N/A | N/A |
| SQL2008R2 | /SetupRawReader: | No | Yes | N/A |
| SQL2008 | /SetupRawReader: | No | Yes | N/A |
| SQL2005 | /SetupRawReader: | No | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstRawReader:_ and _/InstSQLTools:_ can also be used.

SSIS Raw File Reader will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
   /SetupSQLTools:Yes
```
FineBuild also uses the following parameters to help install SSIS Raw File Reader:

| Parameter |  Default Value | Description |
--- | --- | ---
| /RawReaderexe: | RawFileReader.exe | Name of SSIS Raw File Reader program file |

The FineBuild install for SSIS Raw File Reader includes the following:

* [Install SSIS Raw File Reader](#install-ssis-raw-file-reader)
* [Setup Raw File Reader Menu Item](#setup-raw-file-reader-menu-item)

[Top](Install-SSIS-Raw-File-Reader)

----

## Manual SSIS Raw File Reader Install

The following steps show what you would have to do to install SSIS Raw File Reader manually.  FineBuild does all of this work for you automatically.

### Install SSIS Raw File Reader

1) Navigate to the _Additional Components_ folder

   Right-click on _RawFileReader.exe_ and select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/IntegrationServicesExtras/RawReader/Explorer.png|alt=Explorer]]

2) Copy _RawFileReader.exe_ to:

   * For a 32-bit installation: C:\Program Files\Microsoft Visual Studio 8\Common7\Tools 
   * For a 64-bit installation: C:\Program Files (x86)\Microsoft Visual Studio 8\Common7\Tools

### Setup Raw File Reader Menu Item

This will add a menu item for SSIS Raw File Reader to the Integration Services menu

1) Highlight the _RawFileReader.exe_ file

   Right-click and select _Copy_

2) Navigate to the _SQL Server Integration Services_ menu folder on C:\

   Select _Paste Shortcut_

3) Rename the menu shortcut to _Raw File reader_

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install SSIS Dimension Merge SCD](Install-SSIS-Dimension-Merge-SCD) | [Top](Install-SSIS-Raw-File-Reader) | [Configure Reporting Services Instance)](Configure-Reporting-Services-Instance) Next |
--- | --- | ---