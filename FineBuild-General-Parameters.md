| Previous [FineBuild Parameter Syntax](FineBuild-Parameter-Syntax) | [SQL DB Parameters](SQL-DB-Parameters) Next |
--- | ---

The parameters that do not relate to a specific SQL Server service or to Community Tools are given below.  The parameters cover both the basic install and the provisioning that can be performed by SQL FineBuild.

If you are happy that the default value for a given parameter is right for your organisation then you do not need to provide that parameter.

When you run SQL FineBuild you should always provide a _/AdminPassword:_ parameter giving your own password in order to log on automatically after a reboot.

## Index

The parameters are divided into the following sections:

* [Disk Volume and Folder Provisioning](#disk-volume-and-folder-provisioning)
* [FineBuild General Provisioning](#finebuild-general-provisioning)
* [Windows Configuration Provisioning](#windows-configuration-provisioning)
* [Windows Security Provisioning](#windows-security-provisioning)

---
## Disk Volume and Folder Provisioning

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupShares: | Yes | Configure file shares for SQL volumes |
| /DirProg: | Program Files | High level folder for programs |
| /DirTempUser: | Temp | Folder to hold User temporary files |
| /DirTempWin: | Temp | Folder to hold Windows temporary files |
| /LabProg: | Programs | Volume Label to be applied to SQL Programs Volume |
| /LabSystem: | System | Volume Label to be applied to Windows System Volume |
| /LabTempWin: | Temp | Volume Label to be applied to Windows Temporary Files Volume |
| /PathAddComp: | ..\Additional Components | Path to _Additional Components_ folder |
| /VolTempWin: | Temp | Volume Label to be applied to Windows Temporary Files Volume |

[Index](#index)

---
## FineBuild General Provisioning

| Parameter | Default | Comment |
--- | --- | --- 
| /Language: | ENU | Language for the SQL Install |
| /Mode: | QUIET | Level of interaction with Install routines |

[Index](#index)

---
## Windows Configuration Provisioning

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupDCOM: | Yes | Setup DCOM for SQL Server routines |
| /SetupNetBind: | (none) | Setup Network Binding order |
| /SetupNoDefrag: | (none) | Disable Windows disk defragmentation |
| /SetupPowerCfg: | (none) | [Setup Power Configuration](Setup-Power-Configuration) |
| /SetupPS1: | (none) | Install PowerShell V1 |
| /SetupPS2: | Yes | Install PowerShell V2 |

[Index](#index)

---
## Windows Security Provisioning

| Parameter | Default | Comment |
--- | --- | --- 
| /SetupCompliance: | No | Enforce settings to support various Compliance requirements |
| /SetupFirewall: | Yes | Setup Firewall Exemptions |
| /SetupSPN: | Yes | Configure Service Principal Names |
| /SetupTLS12: | (none) | Configure TLS 1.2 |
| /SetupWinAudit: | (none) | [Setup Windows Audit](Setup-Windows-Audit) options |
| /AVCmd: | POWERSHELL Add-MpPreference -ExclusionPath  | Command to run Anti-Virus Exclusions |

[Index](#index)

---

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [FineBuild Parameter Syntax](FineBuild-Parameter-Syntax) | [Top](FineBuild-General-Parameters) | [SQL DB Parameters](SQL-DB-Parameters) Next |
--- | --- | ---