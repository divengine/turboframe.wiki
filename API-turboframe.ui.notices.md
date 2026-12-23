# `turboframe.ui.notices`

Source: [turboframe/ui/notices.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/notices.py). Generated from the code of TurboFrame 0.7.0.dev0 by `tools/wiki_api.py`.

The notifications already gone: a history of `App.notify` and a window that lists it (#20).

Textual's `notify` shows a toast for a few seconds; what it said is then lost, and a user who looked away never
reads that a background task failed. `NoticesMixin` keeps each one (time, severity, title, message; the last
`NoticesMixin.KEEP`), and `NoticesWindow` lists them, the newest first:

```python
class MyApp(NoticesMixin, DesktopApp): ...
```

```python
app.insert_window(NoticesWindow())       # Window > Notifications, say
app.notices                              # [Notice(...), ...], oldest first
```

## Contents

[`Notice`](#class-notice), [`NoticesMixin`](#class-noticesmixin), [`NoticesWindow`](#class-noticeswindow)

### class `Notice`

```python
class Notice
Notice(message: str, title: str = '', severity: str = 'information', when: float = <factory>)
```

Notice(message: 'str', title: 'str' = '', severity: 'str' = 'information', when: 'float' = <factory>)

- **`line() -> str`**

### class `NoticesMixin`

```python
class NoticesMixin
```

Keeps what `notify` showed, in `notices`. Put it before the app's base class.

- **`notify(message: str, *, title: str = '', severity='information', timeout: float | None = None, markup: bool = True) -> None`**

### class `NoticesWindow`

```python
class NoticesWindow(TVWindow)
NoticesWindow(title: str = '', *, number: int = 0)
```

The notifications shown so far, the newest first.

- **`refresh_list() -> None`**
