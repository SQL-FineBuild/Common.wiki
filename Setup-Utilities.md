| Previous Check Install Requirements | [Manual Install](#manual-setup-utilities-processing) | [Setup Cluster Storage Group](Setup-Cluster-Storage-Group) Next |
--- | --- | ---

There are some Windows utility programs the FineBuild relies on, and which must exist in the _\Windows\System32_ folder.  A copy of these utilities is included in the FineBuild_ \Build Scripts_ folder, and if required it will be copied from that folder to the _\Windows\System32_ folder.

These utilities form part of the _Windows 2003 Resource Kit_, and can be used on all operating systems from Windows XP onwards.  It is recommended that each site copy their own version of these utilities into the FindBuild _\Build Scripts_ folder, so there is an assurance that the utilities have come from a source that is trusted.

Download the Windows 2003 Resource Kit from [https://www.microsoft.com/en-gb/download/details.aspx?id=17657](https://www.microsoft.com/en-gb/download/details.aspx?id=17657).  Install it on a Sandbox computer and copy the following utilities to the _\Build Scripts_ folder:

* CACLS.exe
* NTRIGHTS.exe
* REG.exe
* SETSPN.exe

## FineBuild Setup Utilities Processing
Automated processing of Setup Utilities relates to Process Id **0D** in the _FBConfigBuild_ script.

The Setup Utilities processing will always be performed.

[Top](Setup-Utilities)

----
## Manual Setup Utilities Processing

The following steps show what you would have to do to setup Utilities manually.  FineBuild does all of this work for you automatically.

1) Check if the following programs exist in the _\Windows\System32_ folder.  If a program is not found, copy it from the FineBuild _\Build Scripts_ folder.

   | Item | Comment |
   --- | ---
   | CACLS.exe | Command-line program to change security and other attributes of files and folders |
   | NTRIGHTS.exe | Command-line program to change Windows rights and privileges for an account |
   | REG.exe | Command-line program to update the Windows registry |
   | SETSPN.exe | Command-line program to manage Service Principal Names |

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous Check Install Requirements | [Top](Setup-Utilities) | [Setup Cluster Storage Group](Setup-Cluster-Storage-Group) Next |
--- | --- | ---