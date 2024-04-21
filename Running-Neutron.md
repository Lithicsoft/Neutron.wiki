## Running Neutron

Once you've completed the initial setup as outlined in the [Developer Guides](https://github.com/Lithicsoft/Neutron/wiki/Developer-Guides), you can proceed to launch a local server using the following methods:

### Launching the Server

#### Method 1: Using `run.py`

Open your terminal or command prompt and navigate to the Neutron directory. Then, execute the following command:

```bash
python run.py
```

This command will start the Neutron server locally on your machine.

#### Method 2: Using ADPN (Alternative Development Platform)

**Note:** This method is not recommended for general usage due to potential limitations.

If you prefer to use the ADPN environment to start the server, you can do so with the following command:

```bash
./adpn
Username: <Admin Username>
Password: <Admin Password>
start
```

**Important:** Ensure that ADPN is correctly configured and compatible with Neutron before using this method.

### Additional Notes

- Make sure all prerequisites and dependencies mentioned in the [Developer Guides](https://github.com/Lithicsoft/Neutron/wiki/Developer-Guides) are installed and configured before launching the server.
- For troubleshooting or detailed instructions on specific setup configurations, refer to the Neutron documentation or community resources.

By following these steps, you should be able to successfully run the Neutron server locally for development or testing purposes.