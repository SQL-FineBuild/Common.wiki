| Previous [Workstation Build](Workstation-Build) | [License and Acknowledgements](License-and-Acknowledgements) Next |
--- | ---

This is the normal build for DBA Administration machines and any machines that require client tools only.

This build will contain the following components:

*   Client Tools
*   Service Pack and/or Cumulative Update
*   Tools-based Community Components

## The SQLFineClient File

The _SQLFineClient.bat_ file is used to install the SQL Server client tools to a [SQL Administration Server](/wikipage?title=SQL-Administration-Server), or to any other server that requires only the client tools. This file is not intended for use with Express Edition.

## Preparation

1) Prepare the SQL FineBuild install media as described in [SQL Media Preparation](SQL-Media-Preparation).

2) Take a copy of the SQLFineClient.bat file and change any details required for your site. The main options for this file are described below.

3) Run the FineBuild install by using your copy of SQLFineClient.bat. If .Net 3.5 SP1 has not already been installed on your server, a reboot may be performed after this has been installed. FineBuild will continue automatically after a reboot.

## Syntax and Options

See [FineBuild Parameter Syntax](FineBuild-Parameter-Syntax) for details of the colours used in the code example and other syntax details.
```
REM Copyright FineBuild Team © 2008 - 2017.  Distributed under Ms-Pl License
REM
CALL "SqlFineBuild.bat" %*     /Type:Client /IAcceptLicenseTerms         ^
 /DrvProg:E
```
If site standards require that applications are not installed on to the System drive, add a _/DrvProg:_ keyword to specify the drive to hold the client tools.

## Residual Interactive Tasks

There are no residual interactive tasks for a Client build.

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2013 - 2018. [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Workstation Build](Workstation-Build) | [Top](Client-Tools-Only-Build) | [License and Acknowledgements](License-and-Acknowledgements) Next |
--- | --- | ---