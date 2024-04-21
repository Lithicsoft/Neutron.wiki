## Setting Up a Virtual Environment for Neutron Development

To develop Neutron in a controlled and isolated environment, you can use Python's built-in `venv` module to create a virtual environment. This ensures that the project's dependencies are managed separately from other Python projects on your system.

### 1. Creating a Virtual Environment

First, open your terminal or command prompt and navigate to your project directory.

#### On Windows:

```bash
python -m venv Neutron
Neutron\Scripts\activate
```

#### On macOS/Linux:

```bash
python3 -m venv Neutron
source Neutron/bin/activate
```

This will create a new directory named `Neutron` (or another name you choose) containing the virtual environment files. The `activate` script is then executed to activate the virtual environment.

### 2. Installing Required Packages

Once the virtual environment is activated, you can install the necessary Python packages using `pip`.

#### Install from `requirements.txt`:

If you have a `requirements.txt` file listing all dependencies, use the following command:

```bash
pip install -r requirements.txt
```

#### Install Directly:

Alternatively, you can install the required packages directly using `pip`:

```bash
pip install mysql-connector-python google-generativeai python-dotenv Flask-Babel langdetect wikipedia waitress sendgrid markdown gunicorn requests pymysql flask bs4
```

This command installs each package listed, ensuring they are available within the virtual environment for Neutron development.

### 3. Deactivating the Virtual Environment

To deactivate the virtual environment and return to your system's global Python environment, simply run:

```bash
deactivate
```