| Previous [Configure Analysis Services Instance](Configure-Analysis-Services-Instance) | Configure SSIS Connectivity Next |
--- | ---

FineBuild can Configure the options available for Integration Services.

The operation of the Integration Services is controlled by a number of properties.  Some of these need to be set to obtain maximum performance and stability.

| Item | Comment |
--- | ---
| Configure SSIS Connectivity | Configure SSIS connectivity options |
| [Configure SSIS Catalog DB](Configure-SSIS-Catalog-DB) | Configure SSIS Catalog Database |

## FineBuild Configure Integration Services options

The Integration Services options configuration relates to Process Id **5BG**.

FineBuild uses the following parameter to control the _installation_ of Integration Services:

| Parameter | Edition | Value |
--- | --- | ---
| /SetupSQLIS: | any except below | Yes |
| /SetupSQLIS: | Web | N/A |
| /SetupSQLIS: | Workgroup | N/A |
| /SetupSQLIS: | Express | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/InstSQLIS:_ can also be used.

Integration Services is not installed for a FineBuild _Client_ install.

FineBuild will perform Integration Services options configuration for each of the tabs given above.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure Analysis Services Instance](Configure-Analysis-Services-Instance) | [Top](Configure-Integration-Services-Instance) | Configure SSIS Connectivity Next |
--- | --- | ---