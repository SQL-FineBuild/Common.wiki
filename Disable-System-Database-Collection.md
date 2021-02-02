| Previous [Setup MDW Job Proxy](Setup-MDW-Job-Proxy) | [Manual Configuration](#manual-configure-mdw-data-collectors) | [Configure Policy Based Management](Configure-Policy-Based-Management) Next |
--- | --- | ---

FineBuild can disable System Database query statistics data collection.

By default the MDW data collection process will include data for the system databases.  The information for the system databases is of little use for performance tuning purposes and requires a meaningful amount of disk space to store it.  Microsoft have documented how to disable the collection process for the System Databases in [KB2793580](https://web.archive.org/web/20190424201515/https://support.microsoft.com/en-us/help/2793580/fix-an-update-enables-you-to-exclude-system-databases-from-query-stati).

## FineBuild Disable System Database Collection

FineBuild will automatically perform the steps given in KB2793580 to disable System Database Collection.

[Top](Disable-System-Database-Collection)

----

## Manual Configure MDW Data Collectors

The following steps show what you would have to do for manual Disable System Database Collection.  FineBuild does all of this work for you automatically.

Perform the process given in  [KB2793580](https://web.archive.org/web/20190424201515/https://support.microsoft.com/en-us/help/2793580/fix-an-update-enables-you-to-exclude-system-databases-from-query-stati).

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup MDW Job Proxy](Setup-MDW-Job-Proxy) | [Top](Disable-System-Database-Collection) | [Configure Policy Based Management](Configure-Policy-Based-Management) Next |
--- | --- | ---