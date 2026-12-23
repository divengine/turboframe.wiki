# Charts, Colors and Images

A colour and its attributes chosen in a dialog, bars with a legend, plots on axes, and an image's preview. The colour dialog and the bars are TurboFrame's own and need nothing; plots and images use maintained Textual extensions behind two extras, as the [capability matrix](https://github.com/divengine/turboframe/blob/main/docs/capability-matrix.md) (5.2) decided.

| | |
|---|---|
| Use it for | letting the user choose a colour or a style; showing figures as bars or lines; previewing an image file |
| Import | `from turboframe.ui.colorpicker import pick_colour, pick_attribute, Attribute`, `from turboframe.ui.charts import BarChart, Chart`, `from turboframe.ui.images import ImagePreview, prepare` |
| Needs | nothing for the colour dialog and `BarChart`; `pip install "turboframe[charts]"` for `Chart` (textual-plotext, MIT), `pip install "turboframe[images]"` for pixels in `ImagePreview` (textual-image, LGPL-3.0-or-later, Python 3.12 or later: on 3.11 the preview is the file's name and size). On `main`, after v0.6.1 |
| Example | [examples/charts/charts_desk.py](https://github.com/divengine/turboframe/blob/main/examples/charts/charts_desk.py) (`--mono`, `--ascii`); the catalog has "Bars with a legend" and "A colour and attributes" |

![Bars with a legend, a plot of two series in the theme's colours, an image in half cells, and the colour dialog](images/charts.png)

## A colour and attributes

```python
colour = await pick_colour(app, "yellow")                          # "lightcyan", "#336699" or None
attribute = await pick_attribute(app, Attribute("yellow", "blue"))  # an Attribute or None
```

Call them from a worker. The dialog shows the theme's 16 colours four by four, in their BIOS order; the arrows move, a click chooses, Enter accepts. The name of the colour under the marker is written below the grid, so the choice can be read on a monochrome terminal. The line below takes any slot name or `#RRGGBB`. `pick_attribute` adds a background, bold, italic, underline and reverse, and a sample that changes as you go.

An `Attribute` is a foreground and a background (a slot name, a `#RRGGBB` or `"default"`) and four flags. `attribute.style()` is its Rich style in the theme in force; `str(attribute)` is a Rich style string (`"bold #FFFF55 on #0000AA"`), and `Attribute.parse("bold yellow on blue")` reads one back.

Options > Edit theme has Pick...: the dialog for the role chosen ([[Themes and Colors]]).

## Bars with a legend

```python
chart = BarChart(["Mon", "Tue", "Wed"], {"Sent": [12, 30, 7], "Failed": [1, 4, 0]}, title="Mail")
chart.set_data(labels, series)  # new figures
```

A row per label and series, the value at its end, the legend below. Each series has a theme colour and a fill of its own (`█`, `▓`, `▒`, `░`, all CP437), so on a monochrome terminal (`NO_COLOR`, or a phosphor theme) the series are still told apart. `mono=True` or `False` forces it; `ascii=True` uses `#`, `=`, `+`... for a terminal without block characters. Values are 0 or more.

## Plots on axes

```python
plot = Chart()
plot.lines([1, 2, 3, 4], {"p50": [10, 12, 11, 15], "p99": [40, 55, 38, 61]}, title="Latency (ms)")
plot.scatter(x, series)
plot.bars(labels, series)
```

`Chart` is textual-plotext's `PlotextPlot` in the theme's colours; it is drawn again after a change of theme, and on a monochrome terminal each series loses its colour and gets a marker of its own. `plot.plt` is plotext for anything else. Without the extra, `Chart()` raises `ImportError` saying what to install; `charts_available()` tells first. Plotext draws its lines with its own block characters, outside CP437.

## An image's preview

```python
from turboframe.ui import images

images.prepare()          # before app.run(): ask the terminal what it can draw
app.run()
...
window_content = ImagePreview(Path("photo.png"))
```

A terminal says whether it has the Kitty graphics protocol or Sixel only in answer to a question, and the answer can only be read before Textual reads the keyboard: hence `prepare()`, once, before `run()`. `images.capability()` then says `"kitty"`, `"sixel"`, `"halfcell"` or `"text"`.

| Where | Drawn as |
|---|---|
| A terminal with Kitty graphics or Sixel, after `prepare()` | pixels |
| Any other terminal, after `prepare()` | half cells: two pixels in each cell, by colour |
| The web modes, tests | half cells (nothing is asked) |
| Without the extra, a monochrome terminal, no `prepare()` in a real terminal, a file that is not an image | the file's name, its format and its size in pixels |

`image_info(path)` reads the format and size from the file's first bytes (PNG, GIF, JPEG, BMP, WebP) with no extra.

## See also

- API: [`turboframe.ui.colorpicker`](API-turboframe.ui.colorpicker), [`turboframe.ui.charts`](API-turboframe.ui.charts), [`turboframe.ui.images`](API-turboframe.ui.images)
- [[Themes and Colors]], [[Glyphs]]
