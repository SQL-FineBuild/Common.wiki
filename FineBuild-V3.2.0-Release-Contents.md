| Previous [FineBuild V3.1.0 Release Contents](FineBuild-V3.1.0-Release-Contents) | [FineBuild V3.2.1 Release Contents](FineBuild-V3.2.1-Release-Contents) Next |
--- | ---

FineBuild V3.2.0 introduces:

* Support for SQL Server 2014
* Support for installing on Windows 2012 and Windows 2012 R2, clustered and not clustered
* Updated [Configure Generic Maintenance Processes](Configure-Generic-Maintenance-Processes) to use Ola Hallengren's routines
* New [Configuration Report File](Configuration-Report-File) to show SQL FineBuild parameter values and build status

| Item | Priority | SQL2005 | SQL2008 | SQL2008 R2 | SQL2012 | SQL2014 |
--- | --- | --- | --- | --- | --- | ---
| Support SQL2014 RTM | Must | N/A | N/A | N/A | N/A | Done |
| Added support for Windows 2012 R2 Cluster | Must | N/A | Done | Done | Done | Done |
| Added support for Windows 2012 R2 | Must | N/A | Done | Done | Done | Done |
| Support Windows 2012 Cluster | must | N/A | Done |Done |Done |Done |
| Change Generic Maintenance to use Ola Hallengren's routines  | must | Done | Done | Done | Done | Done |
| Prevent SQL 2008 R2 SP2 SSRS service timeout | must | N/A | N/A | Done | N/A | N/A |
| Add support for IPv6 cluster networking | Must | N/A  | Done | Done | Done | Done |
| Fix DropInstallLogin() not Case Sensitive bug | must | Done | Done | Done | Done | Done |
| Added [Install Windows 2003 KB925336](Install-Windows-2003-KB925336) | must | Done | Done | Done | N/A | N/A |
| Fix CheckSQLAgentReady() for Named Instance install bug | must | Done | Done | Done | Done | Done |
| Change _/Inst..._ and _/Config..._ parameters to also support _/Setup..._ syntax | Want | Done | Done | Done | Done | Done |
| New [Configuration Report File](Configuration-Report-File) | Want | Done | Done | Done | Done | Done |
| Create 7am Diff Backups for all DBs | want | Done | Done | Done | Done | Done |
| For editions with no SQL Agent, get Generic Maint to build Scheduled Tasks | want | Done | Done | Done | Done | Done |
| Fix bug in [Install Performance Dashboard](Install-Performance-Dashboard) for SQL2014 | Want | N/A | N/A | N/A | N/A | Done |
| Automatically detect EXPRESS Edition installation file | Want | Done | Done | Done | Done | Done |
| Fix Empty registry path bug | Want | Done | Done | Done | Done | Done |
| Fix Slipstream Setup bypassed bug | Want | Done | Done | Done | Done | Done |
| Added Install SQL Compact Edition V4 | Want | N/A | N/A | N/A | Done | Done |
| Added [Setup Power Configuration](Setup-Power-Configuration) | Want | Done | Done | Done | Done | Done |
| Added Setup No TCP Chimney Offload | Want | Done | Done | Done | Done | Done |
| Added Setup Buffer Pool Extension | Want | N/A | N/A | N/A | N/A | Done |
| Allow multiple instances of SSAS and SSRS to be installed | want | Done | Done | Done | Done | Done |
| Added SQL2012 SSIS and SQL2014 SSIS to [Configure COM Security](Configure-COM-Security) | want | N/A | N/A | N/A | Done | Done |
| Moved setup of FineBuild internal variables to _ConfigBuild_ routine | want | Done | Done | Done | Done | Done |
| Eliminated temporary command file when rebooting | want | Done | Done | Done | Done | Done |
| Fixed bug with /RESTART:YES | want | Done | Done | Done | Done | Done |
| Added [Install .Net 4.5](Install-.Net-4.5) | want | Done | Done | Done | Done | Done |
| Added [Install Visual Studio 2010 SP1](Install-Visual-Studio-2010-SP1) | want | Done | Done | Done | Done | Done |
| Added [Install SSDT](Install-SSDT) | want | Done | Done | Done | Done | Done |
| Added [Install Plan Explorer](Install-Plan-Explorer) | want | Done | Done | Done | Done | Done |
| Added [Install Plan Explorer SSMS AddIn](Install-Plan-Explorer-SSMS-AddIn) | want | Done | Done | Done | Done | Done |
| Added [Install ZoomIt](Install-ZoomIt) | want | Done | Done | Done | Done | Done |
| Support Domain Managed Accounts | want | N/A | N/A | N/A | Done | Done |
| Support local Virtual Accounts | want | N/A | N/A | N/A | Done | Done |
| Support Local Groups for _/GroupDBA:_ and _/GroupDBANonSA:_ | want | Done | Done | Done | Done | Done |
| Added [Setup WMI Permissions](Setup-WMI-Permissions) | want | Done | Done | Done | Done | Done |
| Powershell enabled for Remote Commands | want | Done | Done | Done | Done | Done |
| Configure Powershell Trusted Host | want | Done | Done | Done | Done | Done |
| Check that network with Client Access to Cluster exists | want | Done | Done | Done | Done |Done |
| Update TCP IPV6 Network Binding order (V4 bindings already updated) | want | Done | Done | Done | Done |Done |
| Validate that Cluster Names not already in use | Nice | Done | Done | Done | Done | Done |
| Automatically find IP Address for Cluster | Nice | Done | Done | Done | Done | Done |
| Check that Cluster IP address is not on Private network | Nice | Done | Done | Done | Done | Done |
| Check that Cluster has a Client Network | Nice | Done | Done | Done | Done | Done |
| Validate that Cluster Disks are actually clustered | Nice | Done | Done | Done | Done | Done |
| Support SQL2005 Slipstream Install | Nice | Done | N/A | N/A | N/A | N/A |
| Added additional Debug variables | Nice | Done | Done | Done | Done | Done |
| Display ProcessId in CMD window if SQL FineBuild fails | Nice | Done | Done | Done | Done | Done |
| Added _/ReportOnly:_ parameter | Nice | Done | Done | Done | Done | Done |
| Added _/TCPPortDAC:_ parameter to set DAC port | Nice | Done | Done | Done | Done | Done |
| Added _/TCPPortDTC:_ parameter to set MSDTC port | Nice | Done | Done | Done | Done | Done |
| FineBuild will automatically restart where possible | Nice | Done | Done | Done | Done | Done |
| Validate that requested Edition has been installed | Nice | Done | Done | Done | Done | Done |
| Added IE Compatibility settings for SSRS 2005 and SSRS 2008 | nice | Done | Done | Done | Done | Done |
| Added _/MaxDop:_ parameter | nice | Done | Done | Done | Done | Done |
| Added _/SetupTempDb:_ parameter | nice | Done | Done | Done | Done | Done |
| Added _/AgentJobHistory:_ parameter | nice | Done | Done | Done | Done | Done |
| Added _/AgentMaxHistory:_ parameter | nice | Done | Done | Done | Done | Done |
| Aded _/Features:_ parameter, allowing additional Features to be included in SQL install | nice | Done | Done | Done | Done | Done |
| _SQL Agent Heartbeat_ job removed from SqlSysManagement.cab | nice | Done | Done | Done | Done | Done |
| Drive space checks now allow 1% margin | nice | Done | Done | Done | Done | Done |
| Added Trace Flag T3023 to [Configure SQL Startup Parameters](Configure-SQL-Startup-Parameters) | nice | Done | Done | Done | Done | Done |
| Added Trace Flag T2371 to [Configure SQL Startup Parameters](Configure-SQL-Startup-Parameters) | nice | N/A | N/A | Done | Done | Done |

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [FineBuild V3.1.0 Release Contents](FineBuild-V3.1.0-Release-Contents) | [Top](FineBuild-V3.2.0-Release-Contents) | [FineBuild V3.2.1 Release Contents](FineBuild-V3.2.1-Release-Contents) Next |
--- | --- | ---