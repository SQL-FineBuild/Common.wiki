| Previous [FineBuild Configuration File](FineBuild-Configuration-File) | [Configuration Report File](Configuration-Report-File) Next |
--- | ---

This page describes the SQL FineBuild Log File. 

The FineBuild Log File is a record of each SQL FineBuild install process.  The log file can be found on the System drive, in the _Program Files\Microsoft SQL Server \FineBuild Logs_ folder.

A separate FineBuild log file is created for each SQL instance that is installed, and for each of the SQL FineBuild Standard Builds.

There are two levels of detail that can be shown in the log file:

* The standard level of detail shows the start and end of each process within SQL FineBuild, plus any important status messages
* An enhanced level of detail is given by adding the following parameter at run time.  This will give additional information during the execution of a process, and can be useful if it is necessary to report a failure of SQL FineBuild

   ```/Debug:Yes```

Details of how to use the FineBuild Log File to resolve problems is given in [FineBuild Troubleshooting](FineBuild-Troubleshooting).

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2020.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [FineBuild Configuration File](FineBuild-Configuration-File) | [Top](FineBuild-Log-File) | [Configuration Report File](Configuration-Report-File) Next |
--- | --- | ---