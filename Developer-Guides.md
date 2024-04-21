## Neutron Developer Guide

### System Requirements

Neutron is designed to run on Windows with a highly compatible and stable environment. It is also being tested for compatibility with Linux. Support for additional environments will be added in future updates.

### Software Requirements

To ensure proper functionality, Neutron requires Python 3, specifically version 3.12.1.

### Dependent Packages

Neutron relies on the following Python packages, which can be installed using `pip`:

```bash
python -m pip install -r requirements.txt
```

- `mysql-connector-python`
- `google-generativeai`
- `Flask-Babel`
- `langdetect`
- `wikipedia`
- `waitress`
- `sendgrid`
- `markdown`
- `gunicorn`
- `requests`
- `pymysql`
- `flask`
- `bs4` (Beautiful Soup)

### API Integration

#### Google Safe Browsing API

To integrate the Google Safe Browsing API, please refer to the [Google Safe Browsing API Documentation](https://developers.google.com/safe-browsing/v4/get-started) for guidelines on obtaining the required API key.

#### Sendgrid API

To enable email functionality within Neutron, you'll need to create a Sendgrid account and obtain an API key from [Sendgrid](https://sendgrid.com).

By following these instructions, you'll have the necessary environment set up to develop Neutron effectively. Remember to securely manage your API keys and reach out for further assistance or clarification if needed.