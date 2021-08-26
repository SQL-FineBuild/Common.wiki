| Previous [FineBuild Special Builds](FineBuild-Special-Builds) | Upgrade from Old Version of SQL Server Next |
--- | ---

The folder names and locations given for SQL Media Preparation are the default values used by FineBuild.  However, run-time parameters can be used to supply different folder names or locations.

This page explains how these parameters can be used.  An [Example Folder Structure](#example-folder-structure) is shown below.

All of the parameter values can be relative path names that relate to the FineBuild folder, but it is recommended that absolute path names are always used.  Path names can also be given as share names.

## Folder Names for SQL Editions

SQL FineBuild will use a process of discovery to find the _SQLMedia_ folder, based on the value of the _/Edition_ parameter and the style of the operating system.  The tables below shows how this discovery works.

The table below maps the _/Edition:_ value to folder name (For example _SQL2016_Std_).  Either the full edition name or the folder suffix can be used with the /Edition: parameter:

| Edition Name | /Edition: | /Edition: | Folder |
--- | --- | --- | ---
| Business Intelligence | "Business Intelligence" | BI | SQL2016_BI |
| Data Center | "Data Center" | DC | SQL2008R2_DC |
| Developer | Developer | Dev | SQL2008_Dev |
| Enterprise | Enterprise | Ent | SQL2014_Ent |
| Enterprise Evaluation | "Enterprise Evaluation" | Eval | SQL2005_Eval |
| Express | Express | Exp | SQL2014_Exp |
| Standard | Standard | Std | SQL2016_Std |
| Web | Web | Web | SQL2012_Web |
| Workgroup | Workgroup | Wkg | SQL2008_Wkg |

If no _/Edition_ parameter is given, SQL FineBuild will default to using _/Edition:Eval_.

The bit style of the operating system and the install language are also included in the discovery process, by the use of further suffixes.  SQL FineBuild will search for the most specific media first, then progressively search for less specific media until a suitable install media folder is found.  In the examples below the _DEU_ folders will not be considered for discovery unless a _/Language:DEU_ parameter is supplied - if no _/Language:_ parameter is given then SQL FineBuild will default to using English.

| OS Type | Folder Name |
--- | ---
| Normal OS, 32 Bit, German language | SQL2005_Std_X86_DEU |
| Normal OS, 64 Bit, Default language | SQL2008R2_Std_X64 |
| Normal OS, 32 Bit, Default language | SQL2014_Std_X86 |
| Core OS, default Bit, German language | SQL2008R2_Std_Core_DEU |
| Normal OS, default Bit, German language | SQL2016_Ent_DEU |
| Core OS, default Bit, Default language | SQL2014_Ent_Core |
| Normal OS, default Bit, Default language | SQL2012_Web |

## Example Folder Structure

The example below shows folder names for many SQL Server versions and editions:

* The top-level folder (SQL Install) can be any name you wish.
* The _Acme SQL Files_ folder is described in [Site SQL Files Folder](Site-SQL-Files-Folder).

[[https://raw.githubusercontent.com/SQL-FineBuild/Common/master/Blob/Overview/AdvancedFeatures/AlternativeMediaFolders/SQLMediaFolders.png|alt=SQL Media Folders]]

## Media Folder Parameters

If you use the folder structure above then the Media Folder parameters can be left at their default values.  If you use a different folder structure then you may need to set the parameters below:

| Parameter | Description |
--- | ---
| /PathAddComp: | Path to the folder containing the FineBuild Additional Components |
| | Specify the path and name of the _\Additional Components_ folder if the default value is not being used. |
| /PathSQLMedia: | Path to the folder containing the Microsoft SQL install media |
| | If the SQL install media is on a DVD mounted (for example) on drive D:\, use _/PathSQLMedia:D_ |
| /PathSQLSP: | Path to the folder containing the SQL Server Service Packs and Cumulative Updates |
| | Specify the path and name of the _\Service Packs_ folder if the default value is not being used. |

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [FineBuild Special Builds](FineBuild-Special-Builds) | [Top](SQL-Media-Folder-Names) | Upgrade from Old Version of SQL Server Next |
--- | --- | ---