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

Your application keeps its own domain and catalogues, with Python's `gettext` or Babel.

API: [[`turboframe.i18n`|API-turboframe.i18n]].
