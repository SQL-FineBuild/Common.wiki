| Previous [Windows Memory Rights](Windows-Memory-Rights) | [SQL Server AWE Property](SQL-Server-AWE-Property) Next |
--- | ---

This section describes the SQL Server Startup switches that affect SQL Server memory management.

This section covers the following items:

* [g Switch](#g-switch)
* [T845 Switch](#t845-switch)
* [Recommendations for SQL Server Startup Switches](#recommendations-for-sql-server-startup-switches)

A number of other SQL Server Startup Switches exist that are not relevant for SQL Server memory management.

## g Switch
This switch controls the amount of memory that is bypassed by SQL Server at the bottom of the Windows memory range.

The _-g  Switch_ is only useful in a 32-bit system, and normally only needed when SQL Server uses more than 12GB memory on a 32-bit system.  It is not needed on a 64-bit system.  SQL Server Books Online has a good descripton of when the -g Switch may be of use.

SQL FineBuild does not automatically set the -g Switch, but it may be included in a FineBuild install by adding the following parameter:
```
  /TF01:g640
```
[Top](SQL-Server-Memory-Startup-Switches)

---

## T845 Switch
This switch allows SQL Server Standard Edition to make use of the Windows _Lock Pages in Memory_ right.  See [Windows Memory Rights](Windows-Memory-Rights) for more details.

SQL FineBuild will automatically apply the _T845 Switch_ when installing SQL Server.

[Top](SQL-Server-Memory-Startup-Switches)

---

## Recommendations for SQL Server Startup Switches
The recommended settings for the Operating System Switches described on this page are given below:

* The [g Switch](#g-switch) should only be used in the situations described in Books Online
* The [T845 Switch](#t845-switch) should always be present when using Standard Edition

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Windows Memory Rights](Windows-Memory-Rights) | [Top](SQL-Server-Memory-Startup-Switches) | [SQL Server AWE Property](SQL-Server-AWE-Property) Next |
--- | --- | ---