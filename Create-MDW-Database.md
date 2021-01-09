| Previous [Configure Management Data Warehouse](Configure-Management-Data-Warehouse) | [Manual Configuration](#manual-create-mdw-database) | [Configure MDW Data Collectors](Configure-MDW-Data-Collectors) Next |
--- | --- | ---

FineBuild can create the Management Data Warehouse database.

The MDW database hosts the performance-related information collected by the MDW data collectors.  

If a centalised MDW is used, the _Create MDW Database_ process should only be performed on the central Mangement Server.  If local MDW databases are used, the _Create MDW Database_ process must be performed on all servers where MDW statistics collection is required.

## FineBuild Create MDW Database

The configuration of the MDW database within FineBuild is broken down into a number of stages, in order to simplify restart processing if any of them fail.

This section describes how to create the MDW database.

The MDW database is created with an initial size of 100MB.  This may need to be adjusted depending on the volume of data collected and the duration for which it is kept.

1) Create the MDW database

   The MDW database is created by Process Id **5EDA**, which runs the following script.  Edit the script to ensure the path names are compatible with the instance on which the database is being installed.
   ```
   SQL…\FineBuild\Build Scripts\DB Create ManagementDW.sql
   ```
2) Setup the MDW Schema

   The setup of the MDW schema is performed by Process Id 5EDB*, which runs a standard script provided with SQL Server.  Prior to running the script, a database option _Snapshot Isolation_ must be set.

   Using SQL Server Management Studio, run the following statement in a query window:
   ```
   ALTER DATABASE ManagementDW SET READ_COMMITTED_SNAPSHOT ON
   ```
   Set the database context to the MDW database, and then run the following script to setup the MDW schema.  The script is found in the folder below.  For a named instance, use the instance name in place of the .MSSQLSERVER\ portion of the folder name:

   _/VolProg_:\Program Files\Microsoft SQL Server\MSSQL10.MSSQLSERVER\MSSQL\Install\Instmdw.sql

3) Setup MDW Authorities

   The authorities needed to run the Data Collectoes are set up by Process Id **5EDC**.  The Data Collectors capture the data that is stored in the MDW

   The following authorities need to be set up in the MDW database for the DBA sysadmin group:
   ```
   CREATE USER [ROOT\GBGGDBAS01](ROOT_GBGGDBAS01)(ROOT_GBGGDBAS01) FOR LOGIN [ROOT\GBGGDBAS01](ROOT_GBGGDBAS01)(ROOT_GBGGDBAS01)
   EXEC SP_ADDROLEMENBER @ROLE='mdw_admin', @MEMBERNAME='ROOT\GBGGDBAS01'
   EXEC SP_ADDROLEMENBER @ROLE='mdw_Writer', @MEMBERNAME='ROOT\GBGGDBAS01'
   EXEC SP_ADDROLEMENBER @ROLE='mdw_reader', @MEMBERNAME='ROOT\GBGGDBAS01'
   ```
   The following authorities need to be set up in the MDW database for the DBA Non-Admin group:
   ```
   CREATE USER [ROOT\GBGGDBAN01](ROOT_GBGGDBAN01)(ROOT_GBGGDBAN01) FOR LOGIN [ROOT\GBGGDBAN01](ROOT_GBGGDBAN01)(ROOT_GBGGDBAN01)
   EXEC SP_ADDROLEMENBER @ROLE='mdw_reader', @MEMBERNAME='ROOT\GBGGDBAN01'
   ```
   The following authorities need to be set up for the account that runs the MDW Data Collector jobs.  In the current version of FineBuild this is always the SQL Server service account:
   ```
   CREATE USER[ROOT\Servgb_SQLDB_0001](ROOT_Servgb_SQLDB_0001)(ROOT_Servgb_SQLDB_0001) FOR LOGIN [ROOT\Servgb_SQLDB_0001](ROOT_Servgb_SQLDB_0001)(ROOT_Servgb_SQLDB_0001)
   EXEC SP_ADDROLEMENBER @ROLE='mdw_writer', @MEMBERNAME='ROOT\Servgb_SQLDB_0001'
   EXEC SP_ADDROLEMENBER @ROLE='mdw_reader', @MEMBERNAME='ROOT\Servgb_SQLDB_0001'
   GRANT ADMINISTER BULK OPERATIONS TO 'ROOT\Servgb_SQLDB_0001'
   ```
   The following authorities need to be set up to allow low-priviledge accounts to view the MDW reports:
   ```
   GRANT VIEW DEFINITION TO [mdw_admin](mdw_admin)
   GRANT VIEW DEFINITION TO [mdw_reader](mdw_reader)
   ```

4) Setup MSDB Authorities

   Certain authorities need to be set up in the msdb database, as described in Connect item 558417

   The MSDB authorities setup is performed by Process Id **5EDD**.  The following role needs to be set up in the MSDB database to provide a framework for granting permission to view the MDW reports:
   ```
   CREATE ROLE [dc_report_reader](dc_report_reader) AUTHORIZATION [dbo](dbo)
   GRANT SELECT ON [dbo](dbo).[syscollector_collection_sets](syscollector_collection_sets) TO [dc_report_reader](dc_report_reader)
   GRANT SELECT ON [dbo](dbo).[syscollector_execution_log](syscollector_execution_log) TO [dc_report_reader](dc_report_reader)
   GRANT SELECT ON [dbo](dbo).[syscollector_config_store](syscollector_config_store) TO [dc_report_reader](dc_report_reader)
   ```
   The following authorities need to be set up in the MSDB database for the DBA Sysadmin group:
   ```
   CREATE USER [ROOT\GBGGDBAS01](ROOT_GBGGDBAS01)(ROOT_GBGGDBAS01) FOR LOGIN [ROOT\GBGGDBAS01](ROOT_GBGGDBAS01)(ROOT_GBGGDBAS01)
   EXEC SP_ADDROLEMEMBER @ROLENAME='dc_report_reader', @MEMBERNAME=' ROOT\GBGGDBAS01'
   ```
   The following authorities need to be set up in the MSDB database for the DBA Non-Sysadmin group:
   ```
   CREATE USER [ROOT\GBGGDBAS01](ROOT_GBGGDBAS01) FOR LOGIN [ROOT\GBGGDBAN01](ROOT_GBGGDBAN01)
   EXEC SP_ADDROLEMEMBER @ROLENAME='dc_report_reader', @MEMBERNAME=' ROOT\GBGGDBAN01'
   ```
   The following authorities need to be set up in the MSDB database for the MDW Job Proxy role:
   ```
   GRANT EXECUTE ON [dbo](dbo).[sp_syscollector_sql_text_lookup](sp_syscollector_sql_text_lookup) TO [dc_proxy](dc_proxy)
   GRANT EXECUTE ON [dbo](dbo).[sp_syscollector_text_query_plan_lookpup](sp_syscollector_text_query_plan_lookpup) TO [dc_proxy](dc_proxy)
   ```

[Top](Create-MDW-Database)

----

## Manual Create MDW Database

The following steps show what you would have to do for manual create MDW Database.  FineBuild does all of this work for you automatically.

1) Using SQL Server Management Studio, navigate to _Data Collection_

   Right-click and select _Configure Management Data Warehouse_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/SSMS.png|alt=SSMS]]

2) The Welcome screen is displayed

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/Welcome.png|alt=Welcome]]

3) Select _Create or upgrade a management data warehouse_

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/SelectTask.png|alt=Select Task]]

4) The Configure Management Data Warehouse Storage window is displayed

   Click _New_ to create the MDW database

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/Storage.png|alt=Location]]

5) Enter the following information then click _OK_ to create the database

   On return to the Configure Management Data Warehouse Storage window, click _Next_ to continue

   | Item | Value |
   --- | ---
   | Database Name | ManagementDW |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/DBName.png|alt=DB Name]]

6) The map logins and Users window is displayed

   Three logins must be mapped to roles in the MDW:

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/MapLogins.png|alt=Map Logins]]

7) Locate the DBA Sysadmin group and grant use of the _mdw_admin_ role

   This will automatically enable the remaining roles

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/DBALogin.png|alt=DBA Login]]

8) Locate the DBA Non-sysadmin group and grant use of the _mdw_reader_ role

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/NonsaLogin.png|alt=DBA Non-sa Login]]

9) Locate the SQL Server service account and grant use of the _mdw_reader_ and _mdw_writer_ roles

   Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/SQLLogin.png|alt=SQL Service login]]

10) The Complete the Wizard window is displayed

    Click _Finish_ to continue

    [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/Complete.png|alt=Complete]]

11) The Configure Data Collection Wizard progress window is displayed

    Click _Close_ to end

    [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/ManagementProcesses/ConfigureManagementDataWarehouse/CreateMDWDatabase/Close.png|alt=Close]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Configure Management Data Warehouse](Configure-Management-Data-Warehouse) | [Top](Create-MDW-Database) | [Configure MDW Data Collectors](Configure-MDW-Data-Collectors) Next |
--- | --- | ---