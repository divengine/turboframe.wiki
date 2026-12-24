# Roadmap

TurboFrame is **alpha**. The latest release is [v0.8.0](https://github.com/divengine/turboframe/releases/tag/v0.8.0); the first was [v0.1.0](https://github.com/divengine/turboframe/releases/tag/v0.1.0). Before 1.0, a minor release may change the API; its notes say how to migrate.

## In v0.1.0

| Area | Modules |
|---|---|
| Application base | `ui.app` (`DesktopApp`), `ui.desktop` (menu bar, status line, command range), `ui.compat` (Alt keys) |
| Windows and lists | `ui.windows` (windows, scroll bars, lists, the locations window), `ui.filter` (type to filter) |
| Dialogs | `ui.dialogs` (message boxes, File, Find and Replace, Go to line, input), `ui.history`, `ui.progress`, `ui.colors` |
| Look | `ui.themes` (nine themes, colour roles, colour depth), `ui.shadow`, `ui.icons`, `text` (glyph policy) |
| Tasks | `process` (child processes, commands), `git` (the git service), `ui.diffview`, `search`, `lsp` (positions, snippets, hovers) |
| Languages | `i18n` (English, Spanish) |
| Tests | `testing` (Pilot helpers, `isolated_config`), `testing.terminal` (the real-terminal plugin) |
| Platforms | Linux and Windows, both required in CI |

## In v0.2.0: stage 1 complete

Stage 1 gathers the generic infrastructure the applications TurboFrame comes from already have.

Released in [v0.2.0](https://github.com/divengine/turboframe/releases/tag/v0.2.0), with its [notes](https://github.com/divengine/turboframe/blob/v0.2.0/releases/0.2.0.md):

- **Completion**: the completion list and the signature box (`ui.completion`, see [[Completion]]).
- **Files**: open and save without losing a byte, list a project's files (`files`, see [[Files]]).
- **Find in files**: a dialog and a results window over a project's files (`ui.findfiles`, see [[Search]]).
- **File watching**: folders watched through the system's notifications, in the `watch` extra (`watch`, see [[Files]]).
- **Language server sessions**: starting a server, its documents, completion, hovers, definitions, references, in the `lsp` extra (`lsp.session`, see [[LSP Helpers]]).
- **Catalogue tooling**: an application's domain, its language chosen, its catalogues made and checked (`i18n`, `i18n_tools`, `testing.i18n`, see [[Languages]]).
- **The editor**: an editor window over Textual's `TextArea`, with diagnostics, marks, gutter marks and completion (`ui.editor`, see [[The Editor]]).
- **The explorer**: a project tree with file operations, members and folder watching (`ui.explorer`, `ui.localmenu`, see [[The Explorer]]).
- **Git windows**: changes, history, branches, stashes and blame, with the features an application offers (`ui.git`, see [[Git and Diffs]]).
- **Shared pieces**: a command run to its end (`process.communicate`, see [[Processes]]), a settings store (`config.JsonStore`, see [[Settings and Recent Files]]), a debugger's list windows (`ui.debugwindows`, see [[Debugger Windows]]), a log window (`ui.editor.LogWindow`, see [[Log and Output Windows]]), a command palette (`ui.palette`, see [[Command Palette]]), Options > Language (`ui.language`, see [[Languages]]), recent files (`recent`, see [[Settings and Recent Files]]).
- **Application flows**: open, save and close; Find and Replace; the language server in the editor (`ui.editing`, `ui.searching`, `ui.lsp`, see [[The Editor]] and [[Application Mixins]]).

What stays in the applications, and why: [the extraction matrix](https://github.com/divengine/turboframe/blob/v0.2.0/docs/extraction-matrix.md#4-what-stays-in-the-applications-and-why).

## In v0.2.1: fixes after adoption

Both applications adopted v0.2.0. [v0.2.1](https://github.com/divengine/turboframe/releases/tag/v0.2.1) fixes what they met ([notes](https://github.com/divengine/turboframe/blob/v0.2.1/releases/0.2.1.md)), with no new component:

- `split_arguments` reads a line as a program receives it on Windows too ([[Processes]]); `communicate` keeps the output written before a timeout.
- Go to file opens at once on a large folder, and an Enter typed early opens the match ([[Command Palette]]).
- Window > Tile leaves the explorer uncovered ([[The Desktop]]); an editor no longer takes the focus from a window opened over it.
- `git_command` returns a bool like the other dispatchers ([[Application Mixins]]); `ListWindow.empty_text()` translates an application's own text ([[Debugger Windows]]); a history that cannot be saved no longer raises.
- Opt-in: an editor that holds `\n` text while the file keeps its own newlines (`EditorWindow.LF`, see [[The Editor]] and [[Files]]).

## In v0.3.0: the web mode

Stage 2 started with [v0.3.0](https://github.com/divengine/turboframe/releases/tag/v0.3.0) ([notes](https://github.com/divengine/turboframe/blob/v0.3.0/releases/0.3.0.md)):

- The [[Web Mode]]: `app --web 127.0.0.1:9090 --res 120x60` serves the same application to a browser, one process per tab, on this machine only, with an address that opens once ([#67](https://github.com/divengine/turboframe/issues/67)).
- Completion tells a slow server from an empty answer, cancels what nobody waits for, and retries an explicit request once ([#69](https://github.com/divengine/turboframe/issues/69); [[LSP Helpers]], [[The Editor]]).
- A menu opened by a click right after a click on the desktop stays open ([#73](https://github.com/divengine/turboframe/issues/73)); an editor revealed before a resize is revealed again ([#68](https://github.com/divengine/turboframe/issues/68)).

## In v0.4.0: the console

[v0.4.0](https://github.com/divengine/turboframe/releases/tag/v0.4.0) ([notes](https://github.com/divengine/turboframe/blob/v0.4.0/releases/0.4.0.md)):

- The [[Console]]: a terminal in a window for the user's shell or any interactive program, a PTY on Linux and ConPTY on Windows, or fed by a channel your application gives (an SSH session), natively and in a browser ([#21](https://github.com/divengine/turboframe/issues/21)). In web mode it is offered only when the application asks, since it is a shell.
- The real-terminal test plugin runs your application at the terminal's full size: tui-test's `COLUMNS=80` had kept it at 80 columns ([[Testing]]).

## In v0.5.0: the hosted web mode

[v0.5.0](https://github.com/divengine/turboframe/releases/tag/v0.5.0) ([notes](https://github.com/divengine/turboframe/blob/v0.5.0/releases/0.5.0.md)):

- The [[Hosted Web Mode]] ([#90](https://github.com/divengine/turboframe/issues/90), pull requests #91 to #104): `app --web-config FILE` serves your application to several people. Accounts live in a YAML file managed with `turboframe web` (Argon2id, never shown). A login desktop runs none of your code. Each tab is a session, with limits, idle and lifetime ends and reconnection. A User menu has Profile and Logout. Each user works in a workspace behind a rooted file system that no path, link or race leaves, and TurboFrame's file components work on it.
- Programs in hosted sessions only inside a sandbox: bubblewrap on Linux, AppContainer with a job object on Windows; none on macOS, where they stay disabled. Git and language servers are off in hosted sessions.
- Window palettes: `TVWindow(palette="cyan")` and five more, in every theme ([[Themes and Colors#window-palettes]]).

## In v0.5.1: two fixes

[v0.5.1](https://github.com/divengine/turboframe/releases/tag/v0.5.1) ([notes](https://github.com/divengine/turboframe/blob/v0.5.1/releases/0.5.1.md)):

- In the hosted sign-in, Login pressed with a field empty puts the cursor in that field; the focus no longer stays on the button, losing what is typed next (#106).
- On Windows, a save tries again, for about one second, a file another program holds open for a moment (git, an antivirus), instead of failing with "Access is denied" (#109).

## In v0.5.2: the console on uv's Pythons

[v0.5.2](https://github.com/divengine/turboframe/releases/tag/v0.5.2) ([notes](https://github.com/divengine/turboframe/blob/v0.5.2/releases/0.5.2.md)):

- On Linux, a [[Console]] starts local programs when the application runs on a Python installed by uv (`uv tool install` included). Before, it said "posix_spawn: setsid unavailable on this platform" ([#112](https://github.com/divengine/turboframe/issues/112)).

## In v0.5.3: the signals of a console's programs

[v0.5.3](https://github.com/divengine/turboframe/releases/tag/v0.5.3) ([notes](https://github.com/divengine/turboframe/blob/v0.5.3/releases/0.5.3.md)):

- On Linux, a [[Console]]'s local programs start with SIGPIPE and SIGXFSZ at their default action, as in any terminal. Before, they inherited them ignored from Python, and `yes | head -1` printed "Broken pipe" ([#115](https://github.com/divengine/turboframe/issues/115)).

## In v0.6.0: the catalog, commands and the desktop's windows

[v0.6.0](https://github.com/divengine/turboframe/releases/tag/v0.6.0) ([notes](https://github.com/divengine/turboframe/blob/v0.6.0/releases/0.6.0.md)):

- An [[Example Catalog]] of the components, each with its code, and three starters to copy ([#11](https://github.com/divengine/turboframe/issues/11)).
- [[Commands]] defined once: menu item, key, status line, hint and palette from one definition, with whether each can run now and whether it is checked ([#12](https://github.com/divengine/turboframe/issues/12)).
- [[Windows and Layout]]: docked windows, split panes, tabbed documents, the window list (Alt+0), every window kept inside a smaller terminal, and the layout kept between runs ([#13](https://github.com/divengine/turboframe/issues/13)).
- A raised window gets its focus back; keys typed while a dialog opens go to its line ([#119](https://github.com/divengine/turboframe/issues/119)).

## In v0.6.1

[v0.6.1](https://github.com/divengine/turboframe/releases/tag/v0.6.1) ([notes](https://github.com/divengine/turboframe/blob/v0.6.1/releases/0.6.1.md)), a maintenance release:

- While a menu is open, the keys stay in it. A window that comes up, is raised from code or is added in the background no longer takes the focus from the menu; before, a menu opened right after a window came up could type an item's letter into the editor. When the menu closes with Esc, the window on top has the focus where it had it; a command the menu runs decides where the focus goes ([#135](https://github.com/divengine/turboframe/issues/135)).

## In v0.7.0

[v0.7.0](https://github.com/divengine/turboframe/releases/tag/v0.7.0) ([notes](https://github.com/divengine/turboframe/blob/v0.7.0/releases/0.7.0.md)), a minor release with eight groups of new components:

- [[Forms and Wizards]] ([#14](https://github.com/divengine/turboframe/issues/14)): typed input lines, a calendar, forms made from a dataclass, a form dialog and wizards.
- The file dialog's options ([#15](https://github.com/divengine/turboframe/issues/15), [[Dialogs]]): file types, sorting, hidden files, breadcrumbs, several files, Save's checks.
- [[Large Data]] ([#16](https://github.com/divengine/turboframe/issues/16)): a table fed a page at a time and a tree whose branches come when opened.
- Settings, themes and keys ([#17](https://github.com/divengine/turboframe/issues/17)): typed settings in layers ([[Settings and Recent Files]]), the user's own themes and their editor ([[Themes and Colors]]), and the keys editor ([[Commands]]).
- [[Viewers]] ([#18](https://github.com/divengine/turboframe/issues/18)): a text file of any size, a hex viewer and editor, and the system's clipboard.
- [[Charts, Colors and Images|Charts-Colors-and-Images]] ([#19](https://github.com/divengine/turboframe/issues/19)): behind the new extras `charts` and `images`.
- [[Tasks and Notifications]] ([#20](https://github.com/divengine/turboframe/issues/20)): background tasks, their dialog and list, error reports, the notifications' history, and bars inline.
- The [[Interaction Contract]] ([#22](https://github.com/divengine/turboframe/issues/22)): what an application can promise, and the checks that hold it.

Under `NO_COLOR` the desktop now starts in the theme made for greys. Rich must be 14.3 or later.

## In v0.8.0

[v0.8.0](https://github.com/divengine/turboframe/releases/tag/v0.8.0) ([notes](https://github.com/divengine/turboframe/blob/v0.8.0/releases/0.8.0.md)), a minor release that completes [#21](https://github.com/divengine/turboframe/issues/21) (its console came in v0.4.0):

- The [[Inspector and Designer]]: the widgets of a running application as a tree, with what each one is (Ctrl+F12 with `TURBOFRAME_INSPECTOR=1`), and forms built field by field, tried at once and written out as a dataclass.

No new dependency or extra. `ui.forms` now passes labels through TurboFrame's catalogue, so a label that is exactly one of TurboFrame's own texts follows the language in force.

## Stage 2

The rest of stage 2, new components that the applications do not have yet, is decided in [issue #9](https://github.com/divengine/turboframe/issues/9). Its first step, the [capability matrix](https://github.com/divengine/turboframe/blob/main/docs/capability-matrix.md) (#10), compares Terminal.Gui v2 with what Textual, textual-vision and TurboFrame already give: TurboFrame stays on Textual, and the few gaps (forms, large tables, a hex viewer, a colour picker, graphs and images) are planned in their own issues. The catalog (#11), commands (#12) and the windows (#13) are done, in v0.6.0. [[Forms and Wizards]] (#14) are done in v0.7.0: typed input lines and a calendar, forms made from a dataclass, a form dialog (`prompt`) and wizards. File dialogs (#15) too: file types, sorting, hidden files, breadcrumbs, several files, Save's checks ([[Dialogs]]). Large data (#16): a table fed by a data source a page at a time and a tree whose branches come when opened ([[Large Data]]). Settings, themes and keys (#17): typed settings in layers ([[Settings and Recent Files]]), themes of the user's and their editor ([[Themes and Colors]]), the keys editor ([[Commands]]). [[Viewers]] (#18): a text file of any size, a hex viewer and editor, the system's clipboard. [[Charts, Colors and Images|Charts-Colors-and-Images]] (#19): a colour and attribute picker, bars with a legend, plots and image previews behind the extras `charts` and `images`. [[Tasks and Notifications]] (#20): background tasks with a dialog, a list and error reports, the notifications' history, a task under a bar inline. The [[Interaction Contract]] (#22): what an application can promise (the keyboard alone, the mouse's keys, any terminal size, text in cells, the clipboard's routes, few colours or none, each language) and the checks that hold it. The [[Inspector and Designer]] (#21, the rest of the issue after the console) are done in v0.8.0: the widgets of a running application (Ctrl+F12 with `TURBOFRAME_INSPECTOR=1`), and forms built field by field and written out as a dataclass; a layout designer is deferred. The known defects are in the [issues](https://github.com/divengine/turboframe/issues).

## Later, or not at all

- **macOS** support, when there is a reason to support it.
- Domain features (languages, generators, a particular platform's tools) stay in applications.

Progress is tracked in the [repository's issues](https://github.com/divengine/turboframe/issues).
