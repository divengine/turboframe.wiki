# Roadmap

TurboFrame is **alpha**. The latest release is [v0.4.0](https://github.com/divengine/turboframe/releases/tag/v0.4.0); the first was [v0.1.0](https://github.com/divengine/turboframe/releases/tag/v0.1.0). Before 1.0, a minor release may change the API; its notes say how to migrate.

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

## Next: v0.5.0, the multiuser web mode (in progress)

A hosted web mode for serving an application to several people over a network ([#90](https://github.com/divengine/turboframe/issues/90)): accounts declared in a YAML file and managed with a `turboframe web` tool, a login desktop, sessions with limits, expiry and reconnection, a User menu with Profile and Logout, and one workspace folder per user behind a rooted file system. The current `--web` and native mode stay as they are. Consoles and running programs stay refused in the hosted mode until an operating system sandbox exists. The design is [docs/multiuser-web.md](https://github.com/divengine/turboframe/blob/main/docs/multiuser-web.md), built one pull request per part in the order of its section 15.

In `main`, not released yet:

- the hosted configuration: `turboframe.web.config.load()` reads and checks the YAML file (server, sessions, login, execution policy, workspaces, accounts), with the `hosted` extra (ruamel.yaml, argon2-cffi) ([#92](https://github.com/divengine/turboframe/pull/92));
- the rooted file system: `turboframe.vfs.RootedFS`, a workspace folder that no path, link, hard link, race or special name leaves, on Linux and Windows ([#93](https://github.com/divengine/turboframe/pull/93));
- window palettes, independent of the web mode: `TVWindow(palette="cyan")` and five more, in every theme ([#94](https://github.com/divengine/turboframe/pull/94), [[Themes and Colors#window-palettes]]).

Isolation of programs and consoles in the hosted mode: one interface with a backend per platform, and never a silent run without isolation. Linux uses bubblewrap ([#95](https://github.com/divengine/turboframe/pull/95), in `main`). Windows uses AppContainer with a job object ([#96](https://github.com/divengine/turboframe/pull/96), in `main`); its negative tests passed on the Windows runner, with consoles inside the container included. macOS has no adequate mechanism (Seatbelt is deprecated and not an API), so programs and consoles stay disabled there in the hosted mode, with a message.

Accounts and sign-in ([#97](https://github.com/divengine/turboframe/pull/97), merged): Argon2id, the same answer and cost for every failure, a throttle per account and per address.

The administration tool ([#98](https://github.com/divengine/turboframe/pull/98), merged): `turboframe web configure`, `config check`, `user` and `workspace`. Passwords are asked twice and never shown, only their hashes are written, and every change is checked as the server would check it before the file is replaced.

The session's context and the execution policy ([#99](https://github.com/divengine/turboframe/pull/99), merged): a hosted session knows who signed in and its workspace. Where programs are not allowed, every place that starts one refuses with the reason, and consoles, git and language servers are hidden.

Sign-ins and sessions ([#100](https://github.com/divengine/turboframe/pull/100), merged): limits per account and per server, idle and lifetime ends with a notice before the lifetime ends, and reconnection that gives a tab back its own session only.

The hosted server ([#101](https://github.com/divengine/turboframe/pull/101), merged): sign-in through a login process that runs none of the application's code, a one-use ticket for the cookie, each session inside the sandbox with its account's folders, and reconnection and logout. The local `--web` mode does not change.

The login desktop and the User menu ([#102](https://github.com/divengine/turboframe/pull/102), in review): the Login dialog, the choice of workspace, Profile, and Logout, which first asks about unsaved changes in other tabs. The page signs in, keeps each tab's session, and reconnects.

Still to come before v0.5.0 is released: the file components on the workspace, and `launch(hosted=True)` with the guide. v0.5.0 is published only when the whole multiuser mode is done.

## Stage 2

The rest of stage 2, new components that the applications do not have yet, is decided in [issue #9](https://github.com/divengine/turboframe/issues/9). The known defects are in the [issues](https://github.com/divengine/turboframe/issues).

## Later, or not at all

- **macOS** support, when there is a reason to support it.
- Domain features (languages, generators, a particular platform's tools) stay in applications.

Progress is tracked in the [repository's issues](https://github.com/divengine/turboframe/issues).
