| Previous [Install First SQL Server Cluster Node](Install-First-SQL-Server-Cluster-Node) | [Install Additional SQL Server Clusters](Install-Additional-SQL-Server-Clusters) Next |
--- | ---

Adding nodes to an existing cluster is less work than creating the first node.

The primary node of the cluster must be active in order to add a SQL Server node to the cluster.

1) Log on to the new cluster node

   You must useg an account that is a member of the local _Administrators_ group and which has domain _Account Operator_ rights.

2) Complete all the non-automated processes described in [Cluster Install Preparation](Cluster-Install-Preparation).  

   The automated portions of Preparatory Tasks will be performed by SQL FineBuild.

3) Add the new node to the SQL cluster

   You should run exactly the same process you used to install the first cluster node, but change the _/Server:_ parameter to reflect the current node.  SQL FineBuild will work out what parameters need to be used with the Microsoft SQL Installer.

4) Complete the [Residual Interactive Tasks](Main-Instance-Server-Build#residual-interactive-tasks) given for [Main Instance Server Build](Main-Instance-Server-Build).

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2014 - 2021.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Install First SQL Server Cluster Node](Install-First-SQL-Server-Cluster-Node) | [Top](Install-Remaining-SQL-Server-Cluster-Nodes) | [Install Additional SQL Server Clusters](Install-Additional-SQL-Server-Clusters) Next |
--- | --- | ---