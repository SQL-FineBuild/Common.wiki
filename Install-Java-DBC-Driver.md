| Previous [Install SQL Best Practice Analyzer](Install-SQL-Best-Practice-Analyzer) | [Manual Install](#manual-java-dbc-driver-install) | [Install OLE Provider for DB2](Install-OLE-Provider-for-DB2) Next |
--- | --- | ---

FineBuild can install and configure the Java DBC Driver as part of the SQL Server install process.  If you do not want to include Java DBC Driver in your FineBuild install, then do not download it.

**Java DBC Driver** is written by Microsoft.  It was chosen to be included in FineBuild because it allows Java applications to access SQL Server.

| Item | Location |
--- | ---
| Java DBC Driver home page | See SQL Server Feature Pack home page https://docs.microsoft.com/en-us/sql/tools/download-sql-feature-packs |
| Java DBC Driver download 8.4 | https://docs.microsoft.com/en-gb/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server |
| Java DBC Driver tutorial | https://www.javatpoint.com/java-jdbc  Note that this tutorial is generic and some class names may be different from those in the Microsoft Java DBC driver. |

## FineBuild Java DBC Driver Install

Automated silent installation of Java DBC Driver is performed by Process Id **4SB** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupJavaDBC: | Yes | Yes | N/A |
| SQL2017 | /SetupJavaDBC: | Yes | Yes | N/A |
| SQL2016 | /SetupJavaDBC: | Yes | Yes | N/A |
| SQL2014 | /SetupJavaDBC: | Yes | Yes | N/A |
| SQL2012 | /SetupJavaDBC: | Yes | Yes | N/A |
| SQL2008R2 | /SetupJavaDBC: | Yes | Yes | N/A |
| SQL2008 | /SetupJavaDBC: | Yes | Yes | N/A |
| SQL2005 | /SetupJavaDBC: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _/InstJavaDBC:_ can also be used.

FineBuild also uses the following parameters to help install Java DBC Driver:

| Parameter |  Default Value | Description |
--- | --- | ---
| /Javaexe: | sqljdbc_4.1.5605.100_enu.exe | Name of Java DBC Driver install file |

The FineBuild install for Java DBC Driver includes the following:

* [Install Java DBC Driver](#install-java-dbc-driver) 
* [Setup Java DBC Help Menu Item](#setup-java-dbc-help-menu-item)
* [Configure Java DBC XPs](#configure-java-dbc-xps)

[Top](Install-Java-DBC-Driver)

----

## Manual Java DBC Driver Install

The following steps show what you would have to do to install Java DBC Driver manually.  FineBuild does all of this work for you automatically.

The screenshots relate to Java DBC V2, but the same process applies to other Java DBC versions.

### Install Java DBC Driver 

This process should only be processed once for each server.

1) Navigate to the _Additional Components_ folder

   Double-click on _sqljdbc_4.0.2206.100_enu.exe_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC Explorer.png|alt=Explorer]]

2) The Winzip Self-Extractor window is displayed

   Set the Unzip folder to _E:\Program Files\Microsoft SQL Server\JDBC Driver_ then click _Unzip_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC Unzip.png|alt=Unzip]]

   All files are unzipped.  Click _OK_ to continue, then click _Close_ on the Winzip Self-Extractor window

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC Extract.png|alt=Extract]]

3) Navigate to "E:\Program Files\Microsoft SQL Server\JDBC Driver\sqljdbc_4.0\enu\xa"

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC Select.png|alt=Select]]

4) For a 32-bit server, click on the X86 folder, otherwise click on the X64 folder

   Right-click on _sqljdbc_xa.dll_ and select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC Copy.png|alt=Copy]]

5) Navigate to _E:\Program Files\Microsoft SQL Server\MSSQL.MSSQLSERVER\MSSQL\Binn_ 

   Select _Paste_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC Paste.png|alt=Paste]]

### Setup Java DBC Help Menu Item

The Java DBC Help menu item is only installed for Java DBC V3 or lower, and only if the _/SetupSQLTools:_ parameter is set to _YES_.  This process only needs to be processed once for each server.

1) Navigate to _E:\Program Files\Microsoft SQL Server\JDBC Driver\sqljdbc_4.0\help_

   Right-click on _default.htm_ and select _Copy_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC HelpCopy.png|alt=Copy Help]]

2) Navigate to the SQL Server Documentation menu folder on C:

   Select _Paste Shortcut_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/ExtraComponents/SQLServerExtras/Java DBC Driver/JavaDBC HelpPaste.png|alt=Paste Help]]

3) Rename the menu shortcut to _Java DBC Help_

### Configure Java DBC XPs

This process must be processed once for each SQL Server instance.

The Java DBC XPs can be configured either by using SQLCMD or within SQL Management Studio.

1) If using SQLCMD:

   Execute the _xa_install.sql_ script found at _E:\Program Files\Microsoft SQL Server\JDBC Driver\sqljdbc_4.0\enu\xa_ to install the Java DBC XPs on to SQL Server instance

2) If using SSMS:

   Run the SQL script _xa_install.sql_ found at _E:\Program Files\Microsoft SQL Server\JDBC Driver\sqljdbc_4.0\enu\xa_

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2011 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install SQL Best Practice Analyzer](Install-SQL-Best-Practice-Analyzer) | [Top](Install-Java-DBC-Driver) | [Install OLE Provider for DB2](Install-OLE-Provider-for-DB2) Next |
--- | --- | ---