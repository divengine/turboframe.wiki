# `turboframe.console`

Source: [turboframe/console/__init__.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/console/__init__.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The console: a terminal inside a TurboFrame window (#21, docs/console.md).

Three parts kept apart: the channel that carries the bytes (`channel`), the emulation (`emulator`, the protocol an engine implements, and `vt`, the adapter that answers programs and encodes input), and the view (`turboframe.ui.console`). The core modules here import no UI library and no engine; SSH is not TurboFrame's.

## Contents
