# `turboframe.ui.images`

Source: [turboframe/ui/images.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/images.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

An image's preview: real pixels where the terminal can show them, cells otherwise, words when nothing else works (#19).

The drawing is textual-image's (the extra `images`: `pip install "turboframe[images]"`; it needs Python 3.12, so on 3.11 the extra installs nothing and the preview is always the words below): the Kitty graphics protocol or Sixel where the terminal answers that it has them, else half cells (two pixels in each cell, by colour). TurboFrame adds when each one is used, and what to show without it:

- `prepare()`: call it before `App.run()`. textual-image asks the terminal what it can draw by writing a
  query and reading the answer from the keyboard's input, which only works before Textual reads it; so the
  question is asked there, once. `capability()` then says what was found: `"kitty"`, `"sixel"`,
  `"halfcell"` or `"text"`.
- `ImagePreview(path)`: the image, through what `prepare()` found; in the web modes (the browser's
  terminal is asked nothing) with half cells; on a monochrome terminal, or without the extra, or before
  `prepare()` in a real terminal, a frame with the file's name, its format and its size in pixels, read from
  the file's first bytes (PNG, GIF, JPEG, BMP, WebP), so a preview never shows something wrong.
- `image_info(path)`: the format and size in pixels, without any extra.

## Contents

[`ImageInfo`](#class-imageinfo), [`ImagePreview`](#class-imagepreview), [`capability`](#capability), [`image_info`](#image_info), [`images_available`](#images_available), [`prepare`](#prepare)

### class `ImageInfo`

```python
class ImageInfo
ImageInfo(format: str, width: int, height: int)
```

ImageInfo(format: 'str', width: 'int', height: 'int')


### class `ImagePreview`

```python
class ImagePreview(Container)
ImagePreview(path: Path, *, name: str | None = None, id: str | None = None, classes: str | None = None)
```

`path` drawn as well as the terminal allows (`mode` says how: `"kitty"`, `"sixel"`, `"halfcell"` or `"text"`).

- **`choose() -> str`**: How to draw: the words when there are no colours, no extra or no question asked in a real terminal.
- **`words() -> Text`**

### `capability`

```python
def capability() -> str
```

What `prepare()` found (`"kitty"`, `"sixel"`, `"halfcell"`, `"text"`), or `"unknown"` before it.

### `image_info`

```python
def image_info(path: Path) -> ImageInfo | None
```

The format and size in pixels of an image file, from its first bytes; None when it is not one of PNG, GIF, JPEG, BMP or WebP (or cannot be read).

### `images_available`

```python
def images_available() -> bool
```

Whether textual-image (the extra `images`) is installed.

### `prepare`

```python
def prepare() -> str
```

Ask the terminal what it can draw, before `App.run()`; returns `capability()`. Without the extra: `"text"`. Asked once.
