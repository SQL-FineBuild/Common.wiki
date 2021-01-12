| Previous [SQL Media Preparation](SQL-Media-Preparation) | [FineBuild Initialisation](FineBuild-Initialisation) Next |
--- | ---

SQL FineBuild can install Machine Learning Services to provide support for R, Python, etc.  Machine Learning Services can only be installed on SQL2016 and above.

The install media for Machine Learning Services must be downloaded before running SQL FineBuild.  If you do not want to install Machine Learning Services then do not download the install media.

The required install media for Machine Learning Services is different for each version of SQL Server.  Additionally, including a CU with the SQL Server install allows the use of upgraded Machine Learning install media.

The Microsoft page giving the download locations is https://docs.microsoft.com/en-us/sql/machine-learning/install/sql-ml-cab-downloads 

This page is valid for all versions of SQL Server.  If you want to install R Services the files starting _SRO_ and _SRS_ must be downloaded.  If you want to install Python the files starting _SPO_ and _SPS_ must be downloaded

All files downloaded must be put in the _\Additional Components_ folder

If you want to install Machine Learning Services you should also include the following parameter when SQL FineBuild is run:
```
/SetupAnalytics:YES
```

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [SQL Media Preparation](SQL-Media-Preparation) | [Top](SQL-2019-Media-Preparation) | [FineBuild Initialisation](FineBuild-Initialisation) Next |
--- | --- | ---