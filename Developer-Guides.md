**Instructions for Developing Neutron:**

**System Requirements:**
To develop Neutron, you need an environment running Windows. New environments will be added and tested in the future to enhance compatibility.

**Software Requirements:**
Ensure you have Python 3.12.1 or a higher version installed to ensure smooth operation.

**Dependent Packages:**
Neutron relies on several dependent packages for its functionality. These include:
- `streamlit`: A Python library for creating web applications.
- `sendgrid`: A cloud-based email service for transactional and marketing emails.
- `requests`: A Python library for making HTTP requests.
- `bs4`: Beautiful Soup, a Python library for web scraping.

**Installation:**
You can install the required packages by running the following command in your terminal:
```bash
python -m pip install -r requirements.txt
```

**API Integration:**
- **Google Safe Browsing API:** \
To access the Google Safe Browsing API, follow the guidelines outlined at: [Google Safe Browsing API Documentation](https://developers.google.com/safe-browsing/v4/get-started). This will guide you through obtaining the necessary API key.
  
- **Sendgrid API:** \
You can create an account and obtain an API key from [Sendgrid](https://sendgrid.com) to enable email functionality within Neutron.

- **Ngrok API (Options for Hosting):** \
You can create an account on [Ngrok](https://ngrok.com/) to obtain an API key. Replace the placeholder `API_KEY` in the templated `ngrok.yml` file and copy it to the directory: `%HOMEPATH %\AppData\Local\ngrok`.

By following these instructions, you'll have the necessary environment set up to develop Neutron effectively. Remember to securely manage your API keys and reach out for further assistance or clarification if needed.