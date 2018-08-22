| Previous [Setup TLS 1.2](Setup-TLS-1.2) | [Manual Install](#manual-setup-no-ssl-v3) | [Setup Group Membership](Setup-Group-Membership) Next |
--- | --- | ---

FineBuild can disable Secure Sockets Layer v3 (SSL v3).  

SSL v3 is vulnerable to hacking and is considered obsolete and it should be disabled wherever possible.

## Security Compliance

Setup No SSL v3 configuration helps to reduce the network surface area available for attack.  If you setup [Security Compliance](Security-Compliance) then Setup No SSL v3 configuration will always be implemented.

## Group Policy Management

The Setup No SSL v3 configuration can be enforced by [Group Policy Management](Group-Policy-Management).

## FineBuild Setup No SSL v3

Processing of Setup No SSL v3 relates to Process Id **1DH** in the _FineBuild1Preparation_ script, and is controlled by the parameters below:

| Install Parameter | Build | SQL Version | Value |
--- | --- | --- | ---
| /SetupNoSSL3: | _FULL_ | Any  | Yes | 
| /SetupNoSSL3: | _CLIENT_ | Any  | Yes | 
| /SetupNoSSL3: | _WORKSTATION_ | Any  | Yes | 

[Top](Setup-No-SSL-v3)

----
## Manual Setup No SSL v3

The following steps show what you would have to do to setup Setup No SSL v3 manually.  FineBuild does all of this work for you automatically.

1) Open the Registry Editor by Start -> Run and type _regedit_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupNoSSLv3/RegeditCmd.png|alt=Regedit Command]]

2) Navigate to _HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Client_.

   If the registry key does not exist then create it.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupNoSSLv3/PathClient.png|alt=Path for Client]]

3) Set the value of the DWORD item _Enabled_ to 0 (zero).  

   If it does not exist then create it

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupNoSSLv3/Disable.png|alt=Disable]]

4) Navigate to _HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Server_.  

   If the registry key does not exist then create it.

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupNoSSLv3/PathServer.png|alt=Path for Server]]

5) Set the value of the DWORD item _Enabled_ to 0 (zero).  

   If it does not exist then create it

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/Preparation/NetworkPreparation/SetupNoSSLv3/Disable.png|alt=Disable]]

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2016 - 2018.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Setup TLS 1.2](Setup-TLS-1.2) | [Top](Setup-No-SSL-v3) | [Setup Group Membership](Setup-Group-Membership) Next |
--- | --- | ---