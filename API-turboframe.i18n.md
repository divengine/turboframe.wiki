# `turboframe.i18n`

Source: [turboframe/i18n.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/i18n.py). Generated from the code by `tools/wiki_api.py`.

The languages of TurboFrame's own texts: gettext catalogues of the `turboframe` domain.

TurboFrame's texts are written in English and marked `_("...")`; `locale/<lang>/LC_MESSAGES/turboframe.mo` holds each translation. An application keeps its own domain for its own texts, and calls `use()` with the language it chose, so both speak the same one. Until it does, TurboFrame speaks English, so an English-only application never shows a translated framework text. A language without a catalogue is English.

## Contents

[`DOMAIN`](#domain), [`LOCALE_DIR`](#locale_dir), [`SOURCE`](#source), [`available`](#available), [`current`](#current), [`system_language`](#system_language), [`use`](#use), [`_`](#_), [`N_`](#n_), [`ngettext`](#ngettext)

### `DOMAIN`

`'turboframe'`

### `LOCALE_DIR`

`PosixPath('/home/rafa/workspace/projects/divengine/turboframe/src/turboframe/locale')`

### `SOURCE`

`'en'`

### `available`

```python
def available() -> list[str]
```

English and the languages with a compiled catalogue.

### `current`

`'en'`

### `system_language`

```python
def system_language() -> str
```

### `use`

```python
def use(language: str) -> str
```

Translate into `language` from now on (English when there is no catalogue). Returns it.

### `_`

```python
def _(text: str) -> str
```

`text` in the interface's language.

### `N_`

```python
def N_(text: str) -> str
```

Mark `text` for translation without translating it now: a text made at import, before the application chose its language, is translated with `_()` where it is shown.

### `ngettext`

```python
def ngettext(singular: str, plural: str, n: int) -> str
```
