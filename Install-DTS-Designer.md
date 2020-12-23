| Previous [Install BIDS Helper](Install-BIDS-Helper) | [Manual Install](#manual-dts-designer-install) | [Install DTS Backup 2000](Install-DTS-Backup-2000) Next |
--- | --- | ---

FineBuild can install and configure the DTS Designer as part of the SQL Server install process.  If you do not want to include DTS Designer in your FineBuild install, then do not download it.

**DTS Designer** is written by Microsoft.  It was chosen to be included in FineBuild to provide the ability to create and edit DTS packages in SQL Server 2005, SQL Server 2008 and SQL Server 2008 R2.

DTS Designer can only be installed with SQL 2005, SQL 2008, or SQL 2008 R2.  It cannot be installed with SQL 2012 or above.

If you do not already use DTS packages then it is strongly recommended that you use SQL Server Integration Services (SSIS) instead of DTS Designer.

If you install DTS Designer you must also [Install SQL 2005 Backward Compatibility](Install-SQL-2005-Backward-Compatibility).

| Page | Location |
--- | ---
| DTS Designer home page | See SQL Server 2005 Feature Pack home page [https://www.microsoft.com/en-us/download/details.aspx?id=24793](https://www.microsoft.com/en-us/download/details.aspx?id=24793) |
| DTS Designer download | [https://www.microsoft.com/en-us/download/confirmation.aspx?id=24793&6B49FDFB-8E5B-4B07-BC31-15695C5A2143=1](https://www.microsoft.com/en-us/download/confirmation.aspx?id=24793&6B49FDFB-8E5B-4B07-BC31-15695C5A2143=1)  This is valid for SQL Server 2005 and above. |
| DTS Designer tutorial and demonstration | [http://www.sqldts.com/278.aspx](http://www.sqldts.com/278.aspx) |

## FineBuild DTS Designer Install

Automated silent installation of DTS Designer is performed by Process Id **4IA** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupDTSDesigner: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2017 | /SetupDTSDesigner: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2016 | /SetupDTSDesigner: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2014 | /SetupDTSDesigner: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2012 | /SetupDTSDesigner: | N/A | N/A | N/A |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008R2 | /SetupDTSDesigner: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2008 | /SetupDTSDesigner: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |
| SQL2005 | /SetupDTSDesigner: | Yes | Yes | Yes |
| | /SetupSQLTools: | No | Yes | Yes |

In order to maintain compatibility with older versions of SQL FineBuild, the parameters _/InstDTSDesigner:_ and _/InstSQLTools:_ can also be used.

FineBuild also uses the following parameters to help install DTS Designer:

| Parameter |  Default Value | Description |
--- | --- | ---
| /DTSmsi: | SQLServer2005_DTS.msi | Name of DTS Designer install file |
| /DTSFix: | KB917406.sqlwb.exe.manifest | Name of DTS Designer fix file for SQL 2005 |

DTS Designer is only included with _CLIENT_ and _WORKSTATION_ builds, but not with a _FULL_ build.  It cannot be installed on SQL2012 or above.

If you want to install it with a _FULL_ build, the following parameter should be added at run time:

   _/SetupSQLTools:Yes_

The FineBuild install for DTS Designer includes the following:

* [Install DTS Designer](#install-dts-designer)
* For SQL 2005, [Apply KB917406 Fix](#apply-kb917406-fix)
* For SQL 2008 and SQL 2008 R2, [Integrate into SSMS and BIDS](#integrate-into-ssms-and-bids)

[Top](install-dts-designer)

----

## Manual DTS Designer Install

The following steps show what you would have to do to install DTS Designer manually.  FineBuild does all of this work for you automatically.

### Install DTS Designer

1) Navigate to the _Additional Components_ folder

   Double-click on _SQLServer2005_DTS.msi_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/IntegrationServicesExtras/DTSDesigner/Explorer.png|alt=Explorer]]

2) The Welcome page is displayed

    Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/IntegrationServicesExtras/DTSDesigner/Welcome.png|alt=Welcome]]

3) Accept the License Agreement

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/IntegrationServicesExtras/DTSDesigner/License.png|alt=License]]

4) Enter the Registration Information

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/IntegrationServicesExtras/DTSDesigner/Registration.png|alt=Registration]]

5) Setup is ready to begin installation

   Click _Install_ to begin the install

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/IntegrationServicesExtras/DTSDesigner/Ready.png|alt=Ready]]

6) Setup has completed successfully

   Click _Finish_ to exit

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/IntegrationServicesExtras/DTSDesigner/Complete.png|alt=Complete]]

### Apply KB917406 Fix

This section is performed for SQL Server 2005 only.

The _sqlwb.exe.manifest_ file supplied with SQL Server 2005 has a known fault (described in [KB917406](https://support.microsoft.com/kb/917406)) that prevents downward compatibility with DTS 2000 from working.  A correct version of this file is held in the FineBuild media, and this must be copied to the relevant program library.

1) Rename the following file:

   Folder for 32-bit installations: ```C:\Program Files\Microsoft SQL Server\90\Tools\Binn\VSShell\Common7\IDE```

   Folder for 64-bit installations: ```C:\Program Files (x86)\Microsoft SQL Server\90\Tools\Binn\VSShell\Common7\IDE```

   Old Name: ```sqlwb.exe.manifest```

   New Name: ```sqlwb.exe.manifest.original```

2) Copy the following file:

   Source Folder: ```FineBuild\Build Scripts```

   Source Name: ```KB917406.sqlwb.exe.manifest```

   Target folder for 32-bit installations: ```C:\Program Files\Microsoft SQL Server\90\Tools\Binn\VSShell\Common7\IDE```

   Target folder for 64-bit installations: ```C:\Program Files (x86)\Microsoft SQL Server\90\Tools\Binn\VSShell\Common7\IDE```

   Target Name: ```sqlwb.exe.manifest```

### Integrate into SSMS and BIDS

This section is performed for SQL Server 2008 and 2008 R2 only.

Certain files for DTS Designer need to be copied to the SQL Server program folders so that DTS Designer can be used with SSMS and BIDS.  This processing is taken from [https://docs.microsoft.com/en-us/previous-versions/sql/sql-server-2008-r2/ms143755(v=sql.105)](https://docs.microsoft.com/en-us/previous-versions/sql/sql-server-2008-r2/ms143755(v=sql.105))

1) To integrate DTS Designer with SSMS:

   Copy the files ```SEMSFC.DLL```, ```SQLGUI.DLL```, and ```SQLSVC.DLL ```

   from ```%ProgramFiles%\Microsoft SQL Server\80\Tools\Binn```

   to ```%ProgramFiles%\Microsoft SQL Server\100\Tools\Binn\VSShell\Common7\IDE```

   Copy the files ```SEMSFC.RLL```, ```SQLGUI.RLL```, and ```SQLSVC.RLL``` 

   from ```%ProgramFiles%\Microsoft SQL Server\80\Tools\Binn\Resources\1033```

   to ```%ProgramFiles%\Microsoft SQL Server\100\Tools\Binn\VSShell\Common7\IDE\Resources\1033```

2) To integrate DTS Designer with BIDS:

   Copy the files ```SEMSFC.DLL```, ```SQLGUI.DLL```, and ```SQLSVC.DLL```

   from ```%ProgramFiles%\Microsoft SQL Server\80\Tools\Binn```

   to ```%ProgramFiles%\Microsoft Visual Studio 9.0\Common7\IDE```

   Copy the files ```SEMSFC.RLL```, ```SQLGUI.RLL```, and ```SQLSVC.RLL```

   from ```%ProgramFiles%\Microsoft SQL Server\80\Tools\Binn\Resources\1033```

   to ```%ProgramFiles%\Microsoft Visual Studio 9.0\Common7\IDE\Resources\1033```

[Top](install-dts-designer)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install BIDS Helper](Install-BIDS-Helper) | [Top](install-dts-designer) | [Install DTS Backup 2000](Install-DTS-Backup-2000) Next |
--- | --- | ---