| Previous Setup No TCP Offload | [Manual Install](#manual-setup-tls-12) | [Setup No SSL v3](Setup-No-SSL-v3) Next |
--- | --- | ---

FineBuild can enable Transport Layer Security v1.2 (TLS 1.2).  TLS 1.2 allows encyption of data between the host and the client, which can significantly improve security.

## Security Compliance

Setup TLS 1.2 configuration helps to reduce the network surface area available for attack.  If you install SQL 2008 or above and setup [Security Compliance](Security-Compliance) then Setup TLS 1.2 configuration will always be implemented.  TLS 1.2 is not available for SQL 2005.

## Group Policy Management

The Setup TLS 1.2 configuration can be enforced by [Group Policy Management](Group-Policy-Management).

## FineBuild Setup TLS 1.2

Processing of Setup TLS 1.2 relates to Process Id **1DG** in the _FineBuild1Preparation_ script, and is controlled by the parameters below:

| Install Parameter | Build | SQL Version | Value |
--- | --- | --- | ---
| /SetupTLS12: | Any | SQL2005  | N/A | 
| /SetupTLS12: | _FULL_ | SQL2008 and above  | Yes | 
| /SetupTLS12: | _CLIENT_ | SQL2008 and above  | Yes | 
| /SetupTLS12: | _WORKSTATION_ | SQL2008 and above  | Yes | 

[Top](Setup-TLS-1.2)

----
## Manual Setup TLS 1.2

The following steps show what you would have to do to setup Setup TLS 1.2 manually.  FineBuild does all of this work for you automatically.

Do not attempt to setup TLS 1.2 if you are installing SQL 2005 or below, as this will prevent clients from connecting to SQL Server.

1) Open the Registry Editor by Start -> Run and type _regedit_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupTLS12/RegeditCmd.png|alt=Regedit Command]]

2) Navigate to _HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Client_.  If the registry key does not exist then create it.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupTLS12/PathClient.png|alt=Path to Client values]]

3) Set the value of the DWORD item _DisabledByDefault_ to 0 (zero).  If it does not exist then create it

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupTLS12/Default.png|alt=Set as Default]]

4) Set the value of the DWORD item _Enabled_ to 1.  If it does not exist then create it

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupTLS12/Enable.png|alt=Enable]]

5) Navigate to _HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server_.  If the registry key does not exist then create it.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupTLS12/PathServer.png|alt=Path to Server values]]

6) Set the value of the DWORD item _DisabledByDefault_ to 0 (zero) and set the DWORD item _Enabled_ to 1.  If either value does not exist then create it

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2016- 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous Setup No TCP Offload | [Top](Setup-TLS-1.2) | [Setup No SSL v3](Setup-No-SSL-v3) Next |
--- | --- | ---