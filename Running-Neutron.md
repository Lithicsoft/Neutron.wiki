**Running Neutron on Your Computer:**

Once you have followed the steps outlined in the Developer Guides, you can easily run Neutron on your computer using the server starter in ADPN:

1. Login into the ADPN
2. Use the `api-config` command and enter the api you have obtained one by one through following the instructions in Developer Guides
3. For using ngrok for hosting, in the ngrok.yml file, you must replace the placeholder API_KEY with your ngrok API KEY, then copy this file to where ngrok's config is located, for different environments there is different paths:
 - Windows: `"%HOMEPATH%\AppData\Local\ngrok\ngrok.yml"`
 - Linux: `"~/.config/ngrok/ngrok.yml"`
 - MacOS (Darwin): `"~/Library/Application Support/ngrok/ngrok.yml"`
4. Type `start` then press [Enter]
5. Press Enter, if you want to stop, type `n` and then [Enter]

By doing this, you'll initiate Neutron and start exploring its functionalities. If you encounter any issues or require further assistance, don't hesitate to reach out for support.