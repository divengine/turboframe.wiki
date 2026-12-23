# `turboframe.ui.charts`

Source: [turboframe/ui/charts.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/charts.py). Generated from the code of TurboFrame 0.7.0.dev0 by `tools/wiki_api.py`.

Charts with a legend, in the theme's colours or none (#19).

Textual has `Sparkline` (one series, no axes). The capability matrix chose not to write a plotting library:

- `BarChart`: TurboFrame's own, with no dependency. Horizontal bars, one row per label and series, the value
  at the end, a legend below. Each series has a colour of the theme and a fill of its own (`█`, `▓`, `▒`,
  `░`...), so on a monochrome terminal (`NO_COLOR`, or a phosphor theme) the series are still told apart;
  `ascii=True` draws them with `#`, `=`, `+`... for a terminal without block characters.
- `Chart`: lines, scatter and bars on axes, through textual-plotext (the extra `charts`:
  `pip install "turboframe[charts]"`). It takes the theme's colours, follows a change of theme, and on a
  monochrome terminal draws every series without colour and with a marker of its own. `charts_available()`
  says whether the extra is installed; without it, `Chart(...)` raises `ImportError` with what to install.

:

```python
chart = BarChart(["Mon", "Tue", "Wed"], {"Sent": [12, 30, 7], "Failed": [1, 4, 0]}, title="Mail")
plot = Chart()
plot.lines([1, 2, 3, 4], {"p50": [10, 12, 11, 15], "p99": [40, 55, 38, 61]}, title="Latency (ms)")
```

## Contents

[`FILLS`](#fills), [`ASCII_FILLS`](#ascii_fills), [`SERIES_SLOTS`](#series_slots), [`BarChart`](#class-barchart), [`Chart`](#class-chart), [`charts_available`](#charts_available), [`monochrome`](#monochrome)

### `FILLS`

`('█', '▓', '▒', '░', '■', '≡', '═', '∙')`

### `ASCII_FILLS`

`('#', '=', '+', '*', 'o', 'x', '%', '@')`

### `SERIES_SLOTS`

`('lightcyan', 'yellow', 'lightgreen', 'lightmagenta', 'lightred', 'white', 'lightblue', 'brown')`

### class `BarChart`

```python
class BarChart(Widget)
BarChart(labels: Sequence[str], series: Mapping[str, Sequence[float]], *, title: str = '', ascii: bool = False, mono: bool | None = None, name: str | None = None, id: str | None = None, classes: str | None = None)
```

Horizontal bars of `series` (a name and a value per label) for `labels`, with a legend.

- **`set_data(labels: Sequence[str], series: Mapping[str, Sequence[float]], *, title: str = '') -> None`**: New labels and series (each as long as `labels`; ValueError otherwise, or for a negative value).
- **`lines() -> list[tuple[str, int | None, float | None]]`**: The rows to draw, as (label, series index, value): a title, a row per label and series, the legend.
- **`get_content_height(container, viewport, width: int) -> int`**
- **`fill(number: int) -> str`**
- **`series_style(number: int) -> Style`**
- **`bar(value: float, top: float, room: int, number: int) -> str`**: A bar of `value` out of `top` in `room` cells.

### class `Chart`

```python
class Chart(PlotextPlot)
Chart(*, mono: bool | None = None, name: str | None = None, id: str | None = None, classes: str | None = None)
```

A plot on axes (lines, scatter, bars) through textual-plotext, in the theme's colours; without colour and with a marker per series on a monochrome terminal (`mono` None: decided by the app).

- **`lines(x: Sequence[float], series: Mapping[str, Sequence[float]], *, title: str = '', xlabel: str = '', ylabel: str = '') -> None`**: A line for each series over `x`, with a legend.
- **`scatter(x: Sequence[float], series: Mapping[str, Sequence[float]], *, title: str = '', xlabel: str = '', ylabel: str = '') -> None`**: The points of each series over `x`, with a legend.
- **`bars(labels: Sequence[str], series: Mapping[str, Sequence[float]], *, title: str = '', xlabel: str = '', ylabel: str = '') -> None`**: Vertical bars of each series for `labels`, side by side, with a legend.

### `charts_available`

```python
def charts_available() -> bool
```

Whether textual-plotext (the extra `charts`) is installed.

### `monochrome`

```python
def monochrome(app) -> bool
```

No colours to tell series apart: `NO_COLOR` is set, or the theme is a monochrome one (phosphor).
