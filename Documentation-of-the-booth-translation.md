### Format of messages in the template 

The user interface is translated using the funcionality included in Django, [django.utils.translation](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/). Any string that should be translated is written in the tamplate (booth.html) using the following notation:

```
{% trans "Hello World" %}
```

The text that should be shown in English is written directly into the template file. This allows anyone who works with the template to see directly what each string represents, allowing them to understand the context of the message and imagine what the view will look like to an user. The message written in the template also serves as an identifier for the string that is to be translated.

### Configuration of the translations

In order to make the translation into other languages work, it was necessary to configure in the Django settings (decide/settings.py).

First, the languages that are supported are defined in the variable `LANGUAGES`. Since decide is supposed to be used for national elections in Spain, we decided to translate the booth into the four main official languages, namely (Castilian) Spanish, Catalan, Basque, and Galician. Each language is defined by its language code according to ISO 639-1.

```
LANGUAGES = (
    ('en', ugettext_lazy('English')),
    ('es', ugettext_lazy('Spanish')),
    ('ca', ugettext_lazy('Catalan')),
    ('eu', ugettext_lazy('Basque')),
    ('gl', ugettext_lazy('Galician'))
)
```

The default language, which is Spanish, is defined in the variable `LANGUAGE_CODE`:

```
LANGUAGE_CODE = 'es-ES'
```

We also have to tell Django where the translation files are going to be located, which is the directory decide/locale:

```
LOCALE_PATHS = (
    'locale',
)
```

Finally, it is necessary to tell Django to activate the translation process:

```
USE_I18N = True
```

### Translation files

The translations are stored in the directory decide/locale. This folder contains one folder for each language (except English, since those messages are already embedded in the template) which name has to be the language code. Each folder in turn contain a directory called LC_MESSAGES, in which a file called django.po is to be created.

Django offers the possibility of creating those files and automatically fills them with the location of the strings in the template and the messages in the original language. To create the folder and file structure for the Spanish translations, for example, we execute:

```
python manage.py makemessages -l 'es'
```

The newly created file contains all of the original messages in the following format:

```
#: booth/templates/booth/booth.html:32
msgid "Change"
msgstr ""
```

The only thing that the translator has to do is to assign a value to mgstr. For the previous message, this result in:

```
#: booth/templates/booth/booth.html:32
msgid "Change"
msgstr "Cambiar"
```

Finally, the .po files have to be compiled into .mo files which is where Django looks for the translations. This is achieved by executing the following command once:

```
python manage.py compilemessages
```