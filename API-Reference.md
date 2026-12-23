# API reference

Every public module of TurboFrame 0.6.0, generated from its code (`tools/wiki_api.py`): what it exports, with signatures and docstrings. The guides explain how the pieces fit; this is the contract. Each page links to the module's source at the release's tag. `turboframe.settings`, `turboframe.ui.data`, `turboframe.ui.fields`, `turboframe.ui.forms`, `turboframe.ui.keymap`, `turboframe.ui.themeeditor`, `turboframe.ui.hexview`, `turboframe.ui.textview`, `turboframe.ui.clipboard`, `turboframe.ui.colorpicker`, `turboframe.ui.charts`, `turboframe.ui.images`, `turboframe.ui.tasks`, `turboframe.ui.notices`, `turboframe.ui.inline` and `turboframe.ui.contract` are newer than 0.6.1: their pages are generated from `main` and link it.

| Module | What it is |
|---|---|
| [`turboframe.process`](API-turboframe.process) | child processes that end with the application; run a command |
| [`turboframe.config`](API-turboframe.config) | an application's settings in a JSON file: the store the components take |
| [`turboframe.settings`](API-turboframe.settings) | typed settings in layers (defaults, files, runtime), versions, corrupt files |
| [`turboframe.recent`](API-turboframe.recent) | the folders and files opened lately, over a store |
| [`turboframe.files`](API-turboframe.files) | a project's files: open and save them safely, list them, read them to search |
| [`turboframe.watch`](API-turboframe.watch) | folders watched for changes made outside the application |
| [`turboframe.git`](API-turboframe.git) | git through its machine formats: status, log, diffs, branches, remotes |
| [`turboframe.search`](API-turboframe.search) | find and replace in plain text |
| [`turboframe.lsp`](API-turboframe.lsp) | Language Server Protocol positions, snippets and hovers |
| [`turboframe.lsp.session`](API-turboframe.lsp.session) | a language server's session: start it, speak to it, end it |
| [`turboframe.text`](API-turboframe.text) | the glyph policy: ASCII and CP437 |
| [`turboframe.i18n`](API-turboframe.i18n) | the framework's language, an application's domain, the language chosen |
| [`turboframe.i18n_tools`](API-turboframe.i18n_tools) | extract, update, compile and check an application's catalogues |
| [`turboframe.ui.app`](API-turboframe.ui.app) | DesktopApp, the base of an application |
| [`turboframe.ui.commands`](API-turboframe.ui.commands) | commands defined once: menus, keys, status line, hints, state, scopes, keys by name |
| [`turboframe.ui.desktop`](API-turboframe.ui.desktop) | the menu bar, the status line, the command range, the focus a window gets back |
| [`turboframe.ui.windows`](API-turboframe.ui.windows) | windows, scroll bars, lists, the locations window |
| [`turboframe.ui.filter`](API-turboframe.ui.filter) | type-to-filter lists and trees |
| [`turboframe.ui.findfiles`](API-turboframe.ui.findfiles) | find in files: the dialog, the search, the results window |
| [`turboframe.ui.palette`](API-turboframe.ui.palette) | Go to file and the command palette: fuzzy matching, the dialog, the mixin |
| [`turboframe.ui.dialogs`](API-turboframe.ui.dialogs) | message boxes, file, find, go to line, input dialogs |
| [`turboframe.ui.history`](API-turboframe.ui.history) | input lines that remember |
| [`turboframe.ui.progress`](API-turboframe.ui.progress) | the progress box |
| [`turboframe.ui.themes`](API-turboframe.ui.themes) | palettes, colour roles, colour depth |
| [`turboframe.ui.colors`](API-turboframe.ui.colors) | Options > Colors |
| [`turboframe.ui.language`](API-turboframe.ui.language) | Options > Language: the interface's language, from the next start |
| [`turboframe.ui.shadow`](API-turboframe.ui.shadow) | Turbo Vision's drop shadows |
| [`turboframe.ui.icons`](API-turboframe.ui.icons) | file marks |
| [`turboframe.ui.diffview`](API-turboframe.ui.diffview) | the diff viewer |
| [`turboframe.ui.completion`](API-turboframe.ui.completion) | the completion list and the signature or documentation box |
| [`turboframe.ui.editor`](API-turboframe.ui.editor) | the editor, its window, the Output and log windows |
| [`turboframe.ui.localmenu`](API-turboframe.ui.localmenu) | Borland's local menu (Alt+F10, a right click) at a place on the screen |
| [`turboframe.ui.layout`](API-turboframe.ui.layout) | the desktop's layout between runs: places, sizes, zoom, stacking |
| [`turboframe.ui.windowlist`](API-turboframe.ui.windowlist) | Window > List (Alt+0): every window, the one on top first |
| [`turboframe.ui.panes`](API-turboframe.ui.panes) | split panes: two widgets and a divider the mouse drags |
| [`turboframe.ui.tabs`](API-turboframe.ui.tabs) | tabbed documents in a window |
| [`turboframe.ui.keymap`](API-turboframe.ui.keymap) | Options > Keys: the commands' keys changed by the user |
| [`turboframe.ui.themeeditor`](API-turboframe.ui.themeeditor) | Options > Edit theme: a theme of the user's, made from one of TurboFrame's |
| [`turboframe.ui.data`](API-turboframe.ui.data) | records from a data source a page at a time: a DataTable and a Tree fed by a source |
| [`turboframe.ui.hexview`](API-turboframe.ui.hexview) | a file's bytes in hexadecimal and as text, changed in place only when asked |
| [`turboframe.ui.textview`](API-turboframe.ui.textview) | a text file of any size, read only, a screen at a time, with Find and Go to line |
| [`turboframe.ui.clipboard`](API-turboframe.ui.clipboard) | the system's clipboard besides the terminal's: copies reach other programs |
| [`turboframe.ui.colorpicker`](API-turboframe.ui.colorpicker) | a colour of the theme's 16 or #RRGGBB, with a background and attributes |
| [`turboframe.ui.charts`](API-turboframe.ui.charts) | bars with a legend in colour, monochrome or ASCII; plots on axes (extra charts) |
| [`turboframe.ui.images`](API-turboframe.ui.images) | an image's preview: Kitty or Sixel, half cells, or its name and size (extra images) |
| [`turboframe.ui.tasks`](API-turboframe.ui.tasks) | background tasks: progress, a dialog to wait for one, the task list, cancel, errors |
| [`turboframe.ui.notices`](API-turboframe.ui.notices) | the notifications already gone: their history and a window that lists it |
| [`turboframe.ui.inline`](API-turboframe.ui.inline) | small applications inline, under the prompt: a task under a bar, then the shell |
| [`turboframe.ui.contract`](API-turboframe.ui.contract) | the interaction contract as checks: keyboard, hotkeys, mouse, focus, resize, theme |
| [`turboframe.ui.fields`](API-turboframe.ui.fields) | typed input lines (numbers, dates, times) and the calendar |
| [`turboframe.ui.forms`](API-turboframe.ui.forms) | typed forms over dataclasses, the form dialog (prompt) and wizards |
| [`turboframe.ui.explorer`](API-turboframe.ui.explorer) | the file explorer: the folder's tree, its file operations, files that unfold |
| [`turboframe.ui.git`](API-turboframe.ui.git) | the Git windows: changes, history, branches, blame, commit, pull and push |
| [`turboframe.ui.debugwindows`](API-turboframe.ui.debugwindows) | a debugger's list windows and call stack |
| [`turboframe.ui.editing`](API-turboframe.ui.editing) | the editors' flows: new, open, save, save as, close, go to line |
| [`turboframe.ui.searching`](API-turboframe.ui.searching) | Find, Replace and Search again in the editor |
| [`turboframe.ui.lsp`](API-turboframe.ui.lsp) | language servers in the editors: completion, diagnostics, definitions, references |
| [`turboframe.ui.compat`](API-turboframe.ui.compat) | terminal compatibility (Alt keys, scroll bars in whole cells) |
| [`turboframe.testing`](API-turboframe.testing) | test helpers and fixtures |
| [`turboframe.testing.i18n`](API-turboframe.testing.i18n) | checks of an application's catalogues, for its tests |
| [`turboframe.testing.terminal`](API-turboframe.testing.terminal) | the real-terminal test plugin |
| [`turboframe.web`](API-turboframe.web) | the same application in a web browser: --web and --res, the launcher |
| [`turboframe.web.server`](API-turboframe.web.server) | the web mode's server: the page, the WebSocket, the sessions, what protects them |
| [`turboframe.console`](API-turboframe.console) | the embedded terminal (console): the package and what it exports |
| [`turboframe.console.channel`](API-turboframe.console.channel) | a console's source of bytes: the Channel protocol and a fake for tests |
| [`turboframe.console.vt`](API-turboframe.console.vt) | the VT adapter: what the console answers, watches and keeps from the program's output |
| [`turboframe.console.emulator`](API-turboframe.console.emulator) | the Emulator protocol: the screen, the history, the cells a view draws |
| [`turboframe.console.avt`](API-turboframe.console.avt) | the emulator on pyavt (asciinema's avt), the console extra |
| [`turboframe.console.session`](API-turboframe.console.session) | a console's pump: channel to emulator, keys and pastes to the program, the redraws |
| [`turboframe.console.local`](API-turboframe.console.local) | a local program on a PTY (Linux) or ConPTY (Windows), and the user's shell |
| [`turboframe.ui.console`](API-turboframe.ui.console) | the console's view, its window and the mixin with New console |
| [`turboframe.hosting`](API-turboframe.hosting) | a hosted session's context: the account, the workspace, its folders, the execution policy |
| [`turboframe.isolation`](API-turboframe.isolation) | the sandbox of hosted sessions: bubblewrap on Linux, AppContainer on Windows |
| [`turboframe.vfs`](API-turboframe.vfs) | RootedFS: a workspace under one root, reached by virtual paths only |
| [`turboframe.workspace`](API-turboframe.workspace) | the paths TurboFrame's file components use: Path natively, the workspace's when hosted |
| [`turboframe.web.config`](API-turboframe.web.config) | the hosted mode's YAML file, read and checked whole |
| [`turboframe.web.auth`](API-turboframe.web.auth) | accounts, Argon2id and the sign-in throttle |
| [`turboframe.web.sessions`](API-turboframe.web.sessions) | sign-ins and sessions: limits, expiry, reconnection |
| [`turboframe.web.hosted`](API-turboframe.web.hosted) | the hosted server (--web-config) |
| [`turboframe.web.admin`](API-turboframe.web.admin) | the turboframe web tool: configure, config check, user, workspace |
| [`turboframe.ui.login`](API-turboframe.ui.login) | the login desktop of the hosted mode |
| [`turboframe.ui.user`](API-turboframe.ui.user) | the User menu: Profile and Logout |
