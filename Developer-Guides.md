**Instructions for Developing Neutron:**

**System Requirements:**
To develop Neutron, you need an environment running Windows. New environments will be added and tested in the future to enhance compatibility.

**Software Requirements:**
Ensure you have Python 3.12.1 or a higher version installed to ensure smooth operation.

**Dependent Packages:**
MonoSearch relies on several dependent packages for its functionality. These include:
- `streamlit`
- `sendgrid`
- `requests`
- `bs4`

**Installation:**
You can install the required packages by running the following command in your terminal:
```bash
python -m pip install -r requirements.txt
```

**Google Safe Browsing API:**
To access the Google Safe Browsing API, begin by following the guidelines outlined at:
https://developers.google.com/safe-browsing/v4/get-started.
This will guide you through obtaining the necessary API key. Once you have obtained the key, proceed to `manager/insert.py` and `manager/edit.py` then replace the placeholder with your Google API key.

**Sendgrid API:**
You can visit https://sendgrid.com to create an account and get yourself an API_KEY, replacing it as a placeholder in `account/main.py`

By following these instructions, you'll have the necessary environment set up to develop Neutron effectively. Feel free to reach out for any further assistance or clarification.