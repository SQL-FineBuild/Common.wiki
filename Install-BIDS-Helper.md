| Previous [Install MDX Studio](Install-MDX-Studio) | [Manual Install](#manual-bids-helper-install) | [Install DTS Designer](Install-DTS-Designer) Next |
--- | --- | ---

FineBuild can install and configure the BIDS Helper as part of the SQL Server install process.  If you do not want to include BIDS Helper in your FineBuild install, then do not download it.

**BIDS Helper** was written by Darren Gosbell (a SQL Server MVP specialising in SSIS) et al, and is now called **BI Developer Extensions**.  It was chosen to be included in FineBuild because it adds extensive functionality to developers of SSIS packages.

If you install Business Intelligence Development Studio or [Install SSDT-BI](Install-SSDT-BI) it is recommended that you also install BI Developer Extensions.

The new location for BI Developer Extensions is https://bideveloperextensions.github.io/

| Item | Location |
--- | ---
| BIDS Helper home page | https://bideveloperextensions.github.io/ |
| BIDS Helper download | For SQL 2012 and above: https://bideveloperextensions.github.io/downloads/<br/>For SQL 2005 to SQL 2008 R2: https://github.com/BIDeveloperExtensions/bideveloperextensions/releases/tag/v1.7.0 |
| BIDS Helper Wikipedia entry | https://en.wikipedia.org/wiki/BIDS_Helper |
| BIDS Helper introduction | http://siddhumehta.blogspot.com/2009/07/ssis-performance-ssis-debugging-ssis.html |

## FineBuild BIDS Helper Install
Automated silent installation of BIDS Helper is performed by Process Id **4BC** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupBIDSHelper: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupBIDSHelper: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupBIDSHelper: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupBIDSHelper: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupBIDSHelper: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupBIDSHelper: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupBIDSHelper: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupBIDSHelper: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstBIDSHelper:_ and _/InstSQLTools:_ can also be used.

BIDS Helper will only be installed if you also install BIDS or SSDT.  It will be installed with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  If you want to install it with a _FULL_ build, the following parameter should be added at run time:
```
  /SetupSQLTools:Yes
```
For SQL2012 and above, the _BI Developer Extensions_ component should be downloaded from the [Visual Studio Marketplace](https://bideveloperextensions.github.io/downloads/).  Therefore no install of this component is offered in SQL FineBuild for these releases of SQL Server.

FineBuild also uses the following parameters to help install BIDS Helper:

| Parameter |  SQL Version |  Default Value | Description |
--- | --- | --- | ---
| /BIDSexe: | SQL 2008R2 | BIDSHelper2008Setup(1.7.0.0).exe | Name of BIDS Helper install file |
| /BIDSexe: | SQL 2008 | BIDSHelper2008Setup(1.7.0.0).exe | Name of BIDS Helper install file |
| /BIDSexe: | SQL 2005 | BIDSHelper2005Setup(1.7.0.0).exe | Name of BIDS Helper install file |

The FineBuild install for BIDS Helper includes the following:

* Perform a BIDS Helper install

[Top](Install-BIDS_Helper)

----

## Manual BIDS Helper Install
The following steps show what you would have to do to install BIDS Helper manually.  FineBuild does all of this work for you automatically.

1) Navigate to the _Additional Components_ folder

   Double-click on BIDS Helper

   | Platform | File |
   --- | ---
   | SQL 2008R2 | Use _BIDSHelper2008Setup(1.7.0.0).exe_ |
   | SQL 2008 | Use _BIDSHelper2008Setup(1.7.0.0).exe_ |
   | SQL 2005 | Use _BIDSHelper2005Setup(1.7.0.0).exe_ |

   The screenshots below show an older release, but the install process is much the same for all releases

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/BusinessIntellegenceExtras/BIDS Helper/Explorer exe.png|alt=Explorer]]

2) The BIDS Helper setup window is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/BusinessIntellegenceExtras/BIDS Helper/Welcome.png|alt=Welcome]]

3) Accept the License Agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/BusinessIntellegenceExtras/BIDS Helper/License.png|alt=License]]

4) Accept the Install Location

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/BusinessIntellegenceExtras/BIDS Helper/Location.png|alt=Install Location]]

5) The BIDS helper install runs, then the completion window is displayed

   Click _Finish_ to end

   The BIDS Helper components will register automatically the first time that the _SQL Server Business Intelligence Development Studio_ (BIDS) is run

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/BusinessIntellegenceExtras/BIDS Helper/Complete.png|alt=Complete]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install MDX Studio](Install-MDX-Studio) | [Top](Install-BIDS_Helper) | [Install DTS Designer](Install-DTS-Designer) Next |
--- | --- | ---