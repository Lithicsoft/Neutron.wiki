ADPN is a tool for server administrators to make managing databases, users and status easier.

To use ADPN, you must have an Admin account (Reliability > 3) and run it with admin rights. By default, the available admin accounts are:\
Username: `Admin`\
Password: `lithicsoft`

ADPN has commands to use, including:\
exit, start, check, sync, sync-fts, log, users-list, users-rel.

- `exit`: Exit ADPN
- `help`: Show all commands.
- `clear`: Clear the terminal.
- `start`: Start the servers needed for MonoSearch.
- `api-config`: Add the necessary API KEY environment variables to the servers.
- `atmt`: Start ATMT STRT with keywords.
- `check`: Lists the data that needs to be censored.
- `sync`: Synchronize the censored database and the parent database (requirement: no data that needs to be censored).
- `sync-fts`: Synchronize data in the root table with the virtual table.
- `log`: Prints the server log.
- `users-list`: Lists the list of users.
- `users-rel`: Changes user reliability through their user id.

ADPN tool can be started via a bat file named `adpn.bat`.