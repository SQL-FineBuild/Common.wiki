| Previous [Configure AS Instance Security Properties](Configure-AS-Instance-Security-Properties) | [Manual Configuration](#manual-configure-as-management-api) | [Configure Integration Services Instance](Configure-Integration-Services-Instance) Next |
--- | --- | ---

FineBuild can Configure the Management API available for Analysis Services.  

The AS Management API should be enabled as shown below.

## FineBuild Configure AS Management API

The AS Management API configuration relates to Process Id **5BFB** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupOLAPAPI: | Yes | Yes | N/A |
| SQL2017 | /SetupOLAPAPI: | Yes | Yes | N/A |
| SQL2016 | /SetupOLAPAPI: | Yes | Yes | N/A |
| SQL2014 | /SetupOLAPAPI: | Yes | Yes | N/A |
| SQL2012 | /SetupOLAPAPI: | Yes | Yes | N/A |
| SQL2008R2 | /SetupOLAPAPI: | Yes | Yes | N/A |
| SQL2008 | /SetupOLAPAPI: | Yes | Yes | N/A |
| SQL2005 | /SetupOLAPAPI: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/ConfigOLAPAPI:_ can also be used.

FineBuild also uses the following parameters to help configure analysis Services Properties:

| Parameter | Default | Description |
--- | --- | ---
| /SetupSQLAS: | Yes | Install SQL Server Analysis Services. |

[Top](Configure-AS-Management-API)

----

## Manual Configure AS Management API

The following steps show what you would have to do for manual AS Management API configuration.  FineBuild does all of this work for you automatically.

1) Register the Analysis Services management DLL

    Open a command window and run the following command.  Replace _\\100\\_ with the value for the SQL Server version you are installing

    | SQL Version | Value |
    --- | ---
    | SQL 2019 | \150\ |
    | SQL 2017 | \140\ |
    | SQL 2016 | \130\ |
    | SQL 2014 | \120\ |
    | SQL 2012 | \110\ |
    | SQL 2008 R2 | \100\ |
    | SQL 2008 | \100\ |
    | SQL 2005 | \90\ |

    For a 64-bit server:
   ```"%WINDIR%\Microsoft.Net\Framework\v2.0.50727\regasm.exe" ^
    "%PROGRAMFILES(X86)%\Microsoft SQL Server\100\SDK\Assemblies\Microsoft.AnalysisServices.dll"
    ```

    For a 32-bit server:
   ```"%WINDIR%\Microsoft.Net\Framework\v2.0.50727\regasm.exe" ^
    "%PROGRAMFILES%\Microsoft SQL Server\100\SDK\Assemblies\Microsoft.AnalysisServices.dll"
    ```

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureAnalysisServicesInstance/ConfigureASManagementAPI/RegisterAPI.png|alt=Register API]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure AS Instance Security Properties](Configure-AS-Instance-Security-Properties) | [Top](Configure-AS-Management-API) | [Configure Integration Services Instance](Configure-Integration-Services-Instance) Next |
--- | --- | ---