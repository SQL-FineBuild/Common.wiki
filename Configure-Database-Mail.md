| Previous [Backup Service Master Key](Backup-Service-Master-Key) | [Manual Configuration](#manual-configure-database-mail) | [Configure SQL Mail](Configure-SQL-Mail) Next |
--- | --- | ---

FineBuild can Configure Database Mail for use by SQL Server Agent.

The Database Mail functionality is used by the SQL Server Agent instance.  It uses SMTP to send and receive mail, and avoids the reliability shortcomings experienced when using MAPI-based mail.

SQL Server must be running using a Domain service account for Database Mail to be configured.

## FineBuild Configure Database Mail

The Database Mail configuration relates to Process Id **5BB** and is controlled by the parameters below:

| SQL Version | Parameter | FULL Build | WORKSTATION Build | CLIENT Build |
 --- | --- | :---: | :---: | :---:
| SQL2019 | /SetupDBMail: | Yes | Yes | N/A |
| SQL2017 | /SetupDBMail: | Yes | Yes | N/A |
| SQL2016 | /SetupDBMail: | Yes | Yes | N/A |
| SQL2014 | /SetupDBMail: | Yes | Yes | N/A |
| SQL2012 | /SetupDBMail: | Yes | Yes | N/A |
| SQL2008R2 | /SetupDBMail: | Yes | Yes | N/A |
| SQL2008 | /SetupDBMail: | Yes | Yes | N/A |
| SQL2005 | /SetupDBMail: | Yes | Yes | N/A |

In order to maintain compatibility with older versions of SQL FineBuild, the parameter _ConfigDBMail_ can also be used.

FineBuild also uses the following parameters to help configure Database Mail:

| Parameter | Default Value | Description |
--- | --- | ---
| /Mailserver: | _see text_ | Name of the Mail Server to be used.  This will default to the nearest Exchange Server in the Domain if one can be found. |
| /DBMailProfile: | Public DB Mail | Database Mail profile name. |

FineBuild will automatically:
1. Enable the use of Database Mail
2. Create a Default Public database mail profile
3. Create a Database Mail account
4. Link the account to the profile

[Top](Configure-Database-Mail)

----
## Manual Configure Database Mail

The following steps show what you would have to do for manual Database Mail configuration.  FineBuild does all of this work for you automatically.

SQL Server must be running using a Domain service account for Database Mil to be configured.

1. Use SQL Server Management Studio to run the following command to enable the use of Database Mail:
```
  SP_Configure 'Database Mail XPs', '1' 
```
2. Navigate to Management -> Database Mail, right-click and select _Configure Database Mail_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/SSMS Config DB Mail.png|alt=SSMS Configure DB Mail]]

3. On the _Select Configuration Task_ page, click _Next_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/Config Task.png|alt=Configuration Task]]

4. If a message similar to the following appears, click _Yes_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/DB Mail Enable.png|alt=DB Mail Enable]]

5. Set the following _New Profile_ value then click on _Add_

    | Option | Value |
    --- | ---
    | Profile name | Public DB Mail |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/New Profile.png|alt=New Profile]]

6. Set the following _New Database Mail Account_ values, then click _OK_

    | Option | Value |
    --- | ---
    | Account Name | SQL Alerts |
    | E-mail address | service account email address |
    | Display name | SQL Server instance name |
    | Server name | SMTP or Exchange server name |
    | Windows authentication | Selected |

    Notes:

    a) The service account email address will always take the form of _serviceaccount@dnsdomain_ (E.G. servgb_sqldb_0001@ROOT.local)

    b) The Exchange server name can be obtained from your Support Centre

    c) If an SMTP server is used, either _Basic_ or _Anonymous_ authentication must be used

    d) Site standards may require _This server requires a secure connection (SSL)_ to be checked

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/Mail Account.png|alt=Mail Account]]

7. On the _New Profile_ page, click _Next_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/New Profile Next.png|alt=Next]]

8. On the _Manage Profile Security_ page, clear the _Show only existing public profiles_ field.

    Set the following _Manage Profile Security_ values, and then click _Next_

    | Option | Value |
    --- | ---
    | Public | Checked |
    | Default Profile | Yes |

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/Manage Profile.png|alt=Manage Profile]]

9. On the _Configure System Parameters_ page, click _Next_

   [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/System Parameters.png|alt=System Parameters]]

10. On the _Complete the Wizard_ page, click _Finish_

     [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/Complete.png|alt=Complete]]

11. On the _Configuring_ page, all operations should show Success.  Click _Close_ to finish.

     [[https://github.com/SQL-FineBuild/Common/blob/master/Blob/SQLConfiguration/InstanceConfiguration/ConfigureDatabaseMail/Configuring.png|alt=Configuring]]

[Top](Configure-Database-Mail)

[Copyright FineBuild Team](Copyright-FineBuild-Team) © 2012 - 2019.  [License and Acknowledgements](License-and-Acknowledgements)

| Previous [Backup Service Master Key](Backup-Service-Master-Key) | [Top](Configure-Database-Mail) | [Configure SQL Mail](Configure-SQL-Mail) Next |
--- | --- | ---