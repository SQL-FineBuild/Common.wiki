| [Proc FB_AGFailover](Proc-FB_AGFailover) | [FineBuild Parameter Inventory](FineBuild-Parameter-Inventory) Next |
--- | ---

The FB_AGPostFailover procedure performs a number of tasks needed following an Availability Group state change.

The tasks included in FB_AGPostFailover are:
* [Reset Job Schedules](#reset-job-schedules)
* [Reset Database Synchronisation](#reset-database-synchronisation)
* [Reset Data Quality Database Authorisation](#reset-data-quality-database-authorisation)

## Reset Job Schedules

SQL FineBuild uses enabling and disabling of SQL Agent Job Schedules to control on which server Jobs are run.

The schedules of all Jobs on the Primary Server are set to Enabled, and the schedules of all jobs on the Secondary Servers are set to Disabled.  This work is done using _sp_update_jobschedule_.

## Reset Database Synchronisation

Availability Group synchronisation is checked and if necessary restarted for all databases on Secondary Servers

## Reset Data Quality Database Authorisation

Authorisation is updated for the Data Quality Databases to reflect the Failover status

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| [Proc FB_AGFailover](Proc-FB_AGFailover) | [Top](Proc-FB_AGPostFailover) | [FineBuild Parameter Inventory](FineBuild-Parameter-Inventory) Next |
--- | --- | ---