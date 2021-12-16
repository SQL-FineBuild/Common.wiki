| Previous [Non-English Versions Of SQL Server](Non-English-Versions-Of-SQL-Server) | [FineBuild Folder Contents](FineBuild-Folder-Contents) Next |
--- | ---

This page contains a brief description of all of the components that make up FineBuild folders.

Everything that FineBuild does is an open book.  VBScript is used for the processing logic because it is easy to understand and is interpreted at run time.

All of the script files have been produced so that the scope and processing in a script matches that given in the FineBuild documentation.  This means that any portion of the install process can either be performed by FineBuild or performed manually and the same results will be achieved.

If you make any changes to the FineBuild scripts, it is important that the scope and processing of a script continues to match the documented FineBuild process.  It would be normal for a Security Team to base security monitoring around the configuration described by the FineBuild documentation, and any deviation in server configuration away from this could result in security alerts being generated.

| Item | Comment |
--- | ---
| | **Included with SQL FineBuild** |
| [FineBuild Folder Contents](FineBuild-Folder-Contents) | Scripts that can be run directly by the FineBuild user |
| [Build Scripts Folder Contents](Build-Scripts-Folder-Contents) | Scripts and other routines that are unlikely to be run directly by the FineBuild user |
| [FineBuild Configuration File](FineBuild-Configuration-File) | Description of the SQL FineBuild Configuration file |
| [FineBuild Log File](FineBuild-Log-File) | Details of the FineBuild Log File |
| [Configuration Report File](Configuration-Report-File) | Details of the Configuration Report |
| | **Created On-Site** |
| [Site SQL Files Folder](Site-SQL-Files-Folder) | Repository of files used to run SQL FineBuild |
| Additional Components Folder | Folder holding install media for components not included in the Microsoft SQL install media |
| Install Audit Folder | Folder holding the [Configuration Report File](Configuration-Report-File) for each completed FineBuild process |
| [Lookup.xml File](Lookup.xml-File) | Contains accounts and passwords, and can be encrypted |
| | **Created by SQL FineBuild** |
| FineBuild State File | Details of the FineBuild State File |
| SPNAudit File | Details of SPNs and allowed Delegations |
| | **SQL FineBuild Design** |
| [Add New SQL Server Version](Add-New-SQL-Server-Version) | The process involved to add a new SQL Server Version to SQL FineBuild |
| [Add New Windows Version](Add-New-Windows-Version) | The process involved to add a new Windows Version to SQL FineBuild |

If a script fails, it can normally be rerun after completing any relevant [FineBuild Troubleshooting](FineBuild-Troubleshooting), except where noted otherwise.  

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2021  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Non-English Versions Of SQL Server](Non-English-Versions-Of-SQL-Server) | [Top](FineBuild-Components-Inventory) | [FineBuild Folder Contents](FineBuild-Folder-Contents) Next |
--- | --- | ---