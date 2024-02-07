**Instructions for Developing MonoSearch:**

**System Requirements:**
To develop MonoSearch, you need an environment running Linux or Windows. New environments will be added and tested in the future to enhance compatibility.

**Software Requirements:**
Ensure you have Python 3.12.1 or a higher version installed to ensure smooth operation.

**Dependent Packages:**
MonoSearch relies on several dependent packages for its functionality. These include:
- `validate_email_address`
- `streamlit`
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
This will guide you through obtaining the necessary API key. Once you have obtained the key, proceed to `manager/insert.py` and replace the placeholder with your Google API key.

By following these instructions, you'll have the necessary environment set up to develop MonoSearch effectively. Feel free to reach out for any further assistance or clarification.