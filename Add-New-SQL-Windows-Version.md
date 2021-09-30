| Previous [Add New SQL Server Version](Add-New-SQL-Server-Version) | [FineBuild Parameter Inventory](FineBuild-Parameter-Inventory) Next |
--- | ---

This section details the steps needed to add a new Windows Version to SQL FineBuild. 
 
The details shown take the form of a worked example for the addition of Windows 2022 to SQL FineBuild.  A similar process can be used to further upgrade SQL FineBuild when the version following Windows 2022 is released.

This process consists of the following steps:

* [FBConfigBuild Changes](#fbconfigbuild-changes)
* [Install Media Changes](#install-media-changes)
* [Validation Changes](#validation-changes)
* [Exploiting The New Windows Version](#exploiting-the-new-windows-version)

[Top](Add-New-Windows-Version)

---

## FBConfigBuild Changes

To be completed

[Top](Add-New-Windows-Version)

---

## Install Media Changes

Adding support for a new Windows version may require updated or additional software to be added to the _\Additional Components_ folder.  If additional software is needed this is likely to require changes to SQL FineBuild in order to install that software.

The most common changes required to support a new Windows version are shown below:

### Update .Net 3.5 install media

   The install file name for all 6.3 versions of the Windows Kernel is the same, but the contents have minor differences for each Windows version.

   To install .Net 3.5 for Windows 2022, the install media supplied with Windows 2022 must be used.  However, all of Windows 2019, Windows 2016 and Windows 10 can use the Windows 2022 install media for .Net 3.5.

1) Mount the install ISO for Windows 2022

   Navigate to the _\sources\sxs_ folder

2) Copy the file with the name starting _microsoft-windows-netfx3_

   Paste this file into the _\Additional Components\Redist\SxS_ folder and overwrite the previous file if it is present

3) Update the Wiki page for the .Net 3.5 install

   Add instructions for downloading for Windows 2022

[Top](Add-New-Windows-Version)

---

## Validation Changes

To be completed

[Top](Add-New-Windows-Version)

---

## Exploiting The New Windows Version

To be completed

[Top](Add-New-Windows-Version)

---

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Add New SQL Server Version](Add-New-SQL-Server-Version) | [Top](Add-New-Windows-Version) | [FineBuild Parameter Inventory](FineBuild-Parameter-Inventory) Next |
--- | --- | ---