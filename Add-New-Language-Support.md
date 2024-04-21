## Adding New Language Support to Neutron

Neutron supports multiple languages, allowing you to contribute translations in your preferred language. Follow these steps to add support for a new language:

### 1. Install Dependency Package

Ensure you have the required package installed by running the following command:

```bash
pip install pybabel
```

### 2. Obtain the Translation Template

1. Navigate to the `app` folder of the Neutron project.
2. Locate the file named `messages.pot`, which contains the English text ready for translation.

### 3. Translate to Your Language

1. Make a copy of `messages.pot` and translate its contents into your target language. Save this file with an appropriate name, e.g., `messages_fr.po` for French translations.

### 4. Initialize Language Configuration

Run the following commands from the terminal, replacing `<your_translation_file>` and `<your_language_iso_code>` accordingly:

```bash
cd app
pybabel init -i <your_translation_file> -d translations -l <your_language_iso_code>
```

For example:

```bash
pybabel init -i messages_fr.po -d translations -l fr
```

### 5. Compile Translations

Once you've initialized the translation, compile the translated messages into a format that Neutron can use:

```bash
pybabel compile -d translations
```

### 6. Add your translation to the application

To incorporate a new language translation into Neutron, follow these steps to modify the source code:

1. **Update `app/language.py`**:
   
   Open the `language.py` file in your application's codebase.

2. **Modify the `LANGUAGES` Dictionary**:
   
   Locate the `LANGUAGES` dictionary within `language.py` and append the following entry:
   
   ```python
   LANGUAGES = {
       'en': 'English',
       'vi': 'Vietnamese',
       '<your_language_iso_code>': '<your_language_name>'
   }
   ```
   
   Replace `<your_language_iso_code>` with the ISO code (e.g., 'fr' for French) and `<your_language_name>` with the corresponding language name (e.g., 'French').

3. **Update the `prompt_list`**:

   Further down in `language.py`, update the `prompt_list` by adding an appropriate prompt for the new language. For example:
   
   ```python
   prompt_list = [' (Please summarize your answer)', ' (Please summarize your answer)', ' (<your_translation>)']

   def prompt():
    if get_locale() == 'en':
        prompt = prompt_list[0]
    elif get_locale() == 'vi':
        prompt = prompt_list[1]
    elif get_locale() == '<your_language_iso_code>':
        prompt = prompt_list[<order_of_your_prompt>]
    return prompt
   ```
   
   Replace `<your_translation>` with a suitable translation prompt in your new language and `<your_language_iso_code>` with the ISO code (e.g., 'fr' for French), <order_of_your_prompt> with order of your prompt in `prompt_list` (start with `0`).


### 7. Update Translations

If you make changes to your translations or if the English source messages are updated, use the following command to update your translations:

```bash
pybabel update -i <your_translation_file> -d translations
```

Ensure to replace `<your_translation_file>` with the updated source file if it has changed.

### 8. Add Your Language

To share your translation with the Neutron community, consider submitting your translated file to the project maintainers.