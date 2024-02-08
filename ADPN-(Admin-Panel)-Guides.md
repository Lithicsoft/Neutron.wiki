ADPN is a tool for server administrators to make managing databases, users and status easier.

To use ADPN, you must have an Admin account (Reliability > 3). By default, the available admin accounts are:\
Username: `Admin`\
Password: `lithicsoftlithicsoft`

ADPN has commands to use, including:\
exit, start, check, sync, sync-fts, log, users-list, users-rel

`exit`: exit ADPN\
`start`: start the servers needed for MonoSearch\
`check`: lists the data that needs to be censored\
`sync`: synchronize the censored database and the parent database (requirement: no data that needs to be censored)\
`sync-fts`: synchronize data in the original table with the virtual table\
`log`: prints the server log\
`users-list`: lists the list of users\
`users-rel`: changes user reliability through their user id

ADPN tool can be started via a bat file named `adpn.bat`