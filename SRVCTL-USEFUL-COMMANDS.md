# What is the SRVCTL


SRVCTL ( Server Control ) is very important utility on RAC Databases for Oracle DBA. You can start and stop the database and instances and move or remove instances and services very easily.

For Example; You have Full Exadata which is 8 nodes RAC, You need to shutdown all instances. You can shutdown and startup all instances with one srvctl command easily.

There are lots of options used with SRVCTL command, these options and their descriptions are as follows:

{{{-d Database Name}}}
{{{-i Instance Name}}}
{{{-s Service Name}}}
{{{-n Node Name}}}
{{{-r Preferred list}}}
{{{-a Available list}}}
{{{-p TAF (Transparent application failover policy)}}}
{{{-v Verbose}}}

## SRVCTL Status and Config Database
You can check all instance status of database as follows.

`srvctl status database -d DB_NAME`


`[oracle@MSDBdbadm01 ~]$ srvctl status database -d MSDB`

`Instance MSDB1 is running on node MSDBdbadm01`

`Instance MSDB2 is running on node MSDBdbadm02`

`Instance MSDB3 is running on node MSDBdbadm03`

`Instance MSDB4 is running on node MSDBdbadm04`

`[oracle@MSDBdbadm01 ~]$`

