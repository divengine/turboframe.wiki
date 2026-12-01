# Languages

TurboFrame's own texts (dialog labels, buttons, messages) are in English, and in Spanish too. They come from TurboFrame's gettext domain, `turboframe`, separate from your application's.

TurboFrame speaks **English until your application chooses**:

```python
from turboframe import i18n

i18n.use("es")                 # TurboFrame's texts in Spanish
i18n.use(i18n.system_language())
print(i18n.available())        # ['en', 'es']
```

Call it when your application chooses its own language, so that both speak the same one. A dialog made after the call shows the new language.

`_(text)` translates in TurboFrame's domain; `N_(text)` marks a text that is translated later (a table of labels, translated where it is shown, as the theme labels are); `ngettext(singular, plural, n)`.

## Your application's texts

Your application keeps its own domain and catalogues. `Domain` holds them, and its `use()` switches your texts and TurboFrame's together:

```python
# myapp/i18n.py
from pathlib import Path
from turboframe.i18n import N_, Domain, choose_language

domain = Domain("myapp", Path(__file__).parent / "locale")   # locale/<lang>/LC_MESSAGES/myapp.mo
_, ngettext = domain.gettext, domain.ngettext

domain.use(choose_language(env="MYAPP_LANGUAGE", program="myapp", setting=settings.get("language")))
```

`choose_language` takes the first of: the environment variable (tests and screenshots set it), `--language` given to the `myapp` command, the stored setting (an Options > Language), and the system's language. `"auto"` passes to the next one. A language without a catalogue is English.

## Making the catalogues

`turboframe.i18n_tools` extracts the texts marked `_()`, `N_()` and `ngettext()`, updates each language's `.po`, and compiles the `.mo` files you ship. It uses Babel, from the `i18n` extra, as a development tool; your application needs only gettext.

```bash
pip install "turboframe[i18n] @ git+https://github.com/divengine/turboframe@<tag>"
python -m turboframe.i18n_tools --domain myapp --src src/myapp extract    # src/myapp/locale/myapp.pot
python -m turboframe.i18n_tools --domain myapp --src src/myapp init es    # a new language
python -m turboframe.i18n_tools --domain myapp --src src/myapp all        # extract, update, compile
python -m turboframe.i18n_tools --domain myapp --src src/myapp check      # what is wrong, if anything
```

Translate the `.po` files with any gettext editor (Poedit, Weblate). Keep the `~hotkey~` marks (one letter, unique in its menu or dialog) and the `{placeholders}`.

## Checking them in your tests

`turboframe.testing.i18n` checks a catalogue without Babel. Each function returns what is wrong, so a test asserts an empty list and a failure names every problem:

```python
from turboframe.testing.i18n import catalogue_problems, local_underscore_problems, unique_hotkeys

def test_the_spanish_catalogue():
    assert catalogue_problems(SRC / "locale/es/LC_MESSAGES/myapp.po", src=SRC) == []

def test_menu_hotkeys_are_unique():
    for menu in MyApp.__new__(MyApp).init_menu_bar().items:
        assert unique_hotkeys(i.name for i in menu.sub_menu.items if not i.is_separator) == []

def test_no_local_underscore():
    assert local_underscore_problems(SRC) == []    # `x, _ = ...` beside `_("...")` breaks gettext
```

`catalogue_problems` finds:
- texts marked in the code but missing from the catalogue, and texts the code no longer marks;
- entries that are untranslated or fuzzy;
- placeholders or hotkey marks that differ between the text and its translation, and hotkeys of more than one letter;
- characters wider than one cell;
- a `.mo` older than its `.po`.

API: [[`turboframe.i18n`|API-turboframe.i18n]], [[`turboframe.i18n_tools`|API-turboframe.i18n_tools]], [[`turboframe.testing.i18n`|API-turboframe.testing.i18n]].
