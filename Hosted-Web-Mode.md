# Hosted Web Mode

*New in v0.5.0.*

Your application, served to several people on a network. Each person signs in with an account, works in the
workspaces you assign them, and gets their own sessions, settings and recent files. The local [[Web Mode]]
(`--web`, one browser on this machine) does not change.

![The login desktop](images/hosted-login.png)

## Install

```bash
pip install "turboframe[web,hosted] @ git+https://github.com/divengine/turboframe@v0.5.0"
```

## Add it to your application

```python
from turboframe import web

def main() -> None:
    if web.launch(title="My app", hosted=True):   # --web or --web-config given: served until stopped
        return
    MyApp().run()
```

`hosted=True` is your promise that the application starts programs only through TurboFrame (`turboframe.process`,
the [[Console]]) or checks `turboframe.hosting.current().programs_allowed` first. Paths your code handles itself
come from `turboframe.workspace.path(...)`: a `Path` natively, the workspace's path in a hosted session. TurboFrame's
dialogs, explorer, editor, Find in files, Go to file and recent files already use it.

## Configure and serve

```bash
turboframe web configure /etc/myapp/web.yaml                     # guided: address, TLS or proxy, limits, workspace, account
turboframe web --config /etc/myapp/web.yaml user add ana --workspace docs
turboframe web config check /etc/myapp/web.yaml
myapp --web-config /etc/myapp/web.yaml
```

Passwords are asked twice and never shown; the file keeps only Argon2id hashes and must be private (`chmod 600`).

## What users get

- The **login desktop** before anything of your application runs, then a choice of workspace when they have
  several.
- Your desktop with a **User** menu: **Profile** (account, workspace, when the sign-in ends, whether programs may
  run) and **Logout** (asks about unsaved files in their other tabs, then ends them all).
- Their workspace as `/`: nothing outside it can be named, in any file component.
- One session per tab; a reload takes the same session back; sessions end after an idle time and a lifetime, with
  a notice before.

![The workbench, hosted: the workspace's files, and the User menu](images/hosted-workbench.png)

## Programs

By default hosted sessions do not run programs: no console, no Run, no git, no language servers, and the
application says why. To allow them, run sessions in a sandbox: `execution: {isolation: bubblewrap, programs:
allow}` on Linux, `appcontainer` on Windows. The server tests the sandbox before it starts and never runs sessions
unconfined. macOS has no sandbox, so programs stay off there.

## More

- The full guide, with TLS, Caddy and nginx examples, systemd, AppArmor on Ubuntu, frozen executables and
  troubleshooting: [docs/hosted-web.md](https://github.com/divengine/turboframe/blob/v0.5.0/docs/hosted-web.md).
- The design and its reasons: [docs/multiuser-web.md](https://github.com/divengine/turboframe/blob/v0.5.0/docs/multiuser-web.md).
- A sample: the workbench with `examples/workbench/hosted.yaml`.
- The API: [`turboframe.web.config`](API-turboframe.web.config), [`turboframe.hosting`](API-turboframe.hosting), [`turboframe.workspace`](API-turboframe.workspace), [`turboframe.vfs`](API-turboframe.vfs).
