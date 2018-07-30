| Previous [Setup Utilities](Setup-Utilities) | [Manual Install](#manual-setup-cluster-storage-group-processing) | [Setup Server Name](Setup-Server-Name) Next |
--- | --- | ---

FineBuild will set a Cluster Group to be used for unallocated storage.  This is done so that management of storage can be done in a similar fashion regardless of the version of Windows that is being used.

## FineBuild Setup Cluster Storage Group Processing

Automated processing of Setup Cluster Storage Group relates to Process Id *1AB* in the _FineBuild1Preparation_ script.

FineBuild will always perform this processing if a SQL Server Cluster install is being performed.

SQL FineBuild uses the following parameter to help configure the Cluster Storage Group.  The name of the group is correct for US English but may be different in other languages

| Parameter | Default Value | Description |
--- | --- | ---
| /ClusStorage: | Available Storage | Language-specific name of Cluster Storage Group |

[Top](Setup-Cluster-Storage-Group)

----
## Manual Setup Cluster Storage Group Processing

The following steps show what you would have to do to setup Cluster Storage Group manually.  FineBuild does all of this work for you automatically.

This processing should always perform this processing if a SQL Server Cluster install is being performed.

1) Run the following command to set up the Cluster Storage group.  

   Replace _ClusterName_ with the name of the Windows Cluster, and replace _GroupName_ with the name of the Cluster Storage group.
```
  CLUSTER "ClusterName" GROUP "GroupName" /CREATE
```
[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup Utilities](Setup-Utilities) | [Top](Setup-Cluster-Storage-Group) | [Setup Server Name](Setup-Server-Name) Next |
--- | --- | ---