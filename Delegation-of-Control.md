| Previous [Cluster Install Preparation](Cluster-Install-Preparation) | [Install First SQL Server Cluster Node](Install-First-SQL-Server-Cluster-Node) Next |
--- | ---

If you are installing a cluster where the Domain Controller is at Windows 2012 R2 or above then you need to consider Delegation of Control.  This section contains the following:

* [Delegation of Control Overview](#delegation-of-control-overview)

* [Configure Delegation of Control](#configure-delegation-of-control)

## Delegation of Control Overview
When a Computer Object is created in Active Directory, it inherits the right to create other Computer Objects from the standard Computers container.  This right is needed to bring Cluster Groups online during a SQL Server cluster install.

It is normal practice in most organisation to move the Computer Object to another container more appropriate to the use of the Computer Object.  In Windows 2012 and below the right to create other Computer Objects is retained, but in Windows 2012 R2 and above this right is lost after the Computer Object is moved.  The result is that Cluster Groups can no longer be brought online during a SQL Server cluster install.

In order to overcome this problem, an explicit Delegation of Control must be performed.  This process must be performed manually, it is not possible to automate it within SQL FineBuild.  This issue is discussed further in [http://blogs.technet.com/b/askpfeplat/archive/2014/11/17/when-creating-a-new-resource-or-role-in-windows-server-2012-r2-failover-cluster-the-network-name-fails-to-come-online-or-failed-to-create-associated-computer-object-in-domain.aspx](https://blogs.technet.com/b/askpfeplat/archive/2014/11/17/when-creating-a-new-resource-or-role-in-windows-server-2012-r2-failover-cluster-the-network-name-fails-to-come-online-or-failed-to-create-associated-computer-object-in-domain.aspx)

[Top](Delegation-of-Control)

----
## Configure Delegation of Control

As described above, Delegation of Control is only required if you are installing a SQL Server cluster where the Domain Controller is at Windows 2012 R2 or above.

The Delegation of Control process can only be performed on a Windows Group, therefore the relevant Computer Object must be a member of a Windows Group.  If you are using the recommended [Managed Service Accounts](SQL-Service-Accounts#managed-service-accounts) then both the Service Accounts and the Computer Object must be contained within the same Windows Group, and it is recommended that this group is used as the target for Delegation of Control.

This process must be performed by a user who has _Domain Administrator_ rights.

1) Open the _Active Directory Users and Computers_ console

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/UsersAndComputers.png|alt=UsersAndComputers]]

2) Right-click on any container and select _Delegate Control..._

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/Start.png|alt=Start]]

3) The _Welcome_ windows is displayed.  Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/Welcome.png|alt=Welcome]]

4) The _Select Groups_ window is displayed.  Click _Add_ to select the required Group

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/Groups.png|alt=Groups]]

5) Select the required Group.  Click _OK_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/SelectGroups.png|alt=Select Groups]]

6) The selected groups are shown.  Click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/SelectedGroups.png|alt=Selected Groups]]

7) The _Tasks to Delegate_ window is displayed.

   Select _Create custom task to delegate_ and then click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/CreateTask.png|alt=Create Task]]

8) The _Active Directory Object Type_ window is displayed.

   Select _This folder..._ and then click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/ObjectTypes.png|alt=Object Types]]

9) The _Permissions_ window is displayed

   Select _Creation/Deletion of specific child objects_.

   Scroll down and select _Create Computer objects_ and _Delete Computer objects_, then click _Next_ to continue

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/ComputerObjects.png|alt=Computer Objects]]

10) Delegation of Control is now complete.  Click _Finish_ to end the Wizard

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Overview/AdvancedFeatures/SQLServerClusterInstall/DelegationOfControl/Complete.png|alt=Complete]]


[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2016 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Cluster Install Preparation](Cluster-Install-Preparation) | [Top](Delegation-of-Control) | [Install First SQL Server Cluster Node](Install-First-SQL-Server-Cluster-Node) Next |
--- | --- | ---