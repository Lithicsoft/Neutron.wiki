**ADPN: Administration Panel**

ADPN is a versatile administration panel designed for executing commands related to server management, database operations, and user administration. It grants administrators powerful control over various aspects of system management and user access.

### Access Requirements

Accessing the admin version of ADPN requires specific criteria:

- User account must possess a reliability rating > 3.
- (Optional) The user should run ADPN with administrative privileges.

For first-time server setup, users may need to:

1. **Start the Server**: Initiate the server environment.
2. **Create an Account**: Manually create an account with a reliability rating of 4 using tools like MySQL Workbench, DBeaver, or MySQL Command Line.

### Key Commands

ADPN supports several essential commands for system management and user control:

- **exit**: Terminate ADPN.
- **help**: Display available commands.
- **clear**: Clear the terminal screen.
- **start**: Launch required servers for MonoSearch.
- **api-config**: Set up necessary API KEY environment variables for servers.
- **check**: Display data requiring censorship.
- **sync**: Synchronize censored database with the main database (requires no data needing censorship).
- **log**: View server logs.
- **users-list**: Retrieve a list of users.
- **users-rel**: Modify user reliability using their user ID.

### Startup Instructions

To launch ADPN:

- **Linux**: Execute `adpn.sh`.
- **Windows**: Run `adpn.bat`.