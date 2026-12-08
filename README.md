# rexpresence

[![CI](https://github.com/Luqueee/rexpresence/actions/workflows/ci.yml/badge.svg)](https://github.com/Luqueee/rexpresence/actions/workflows/ci.yml)

Show your active [Rex](https://www.superlogical.com/rex) group and tool on your Discord profile. rexpresence runs locally, connects to the Discord desktop app, and updates your activity as you work.

By default, the card shows the current tool and group. Tab and pane names are optional, and you can pause sharing or make individual groups private.

## Features

- **Follow your work:** on macOS, automatically follow the selected local or remote Rex group.
- **Personalize the card:** choose the two text lines, image and elapsed timer; optionally include the active tab and pane.
- **Control privacy:** pause sharing, hide a group, or display custom public text.
- **Use the Rex command palette:** preview and apply changes without leaving Rex.
- **Run in the background:** optionally start at login on macOS.

## Demo

[![Demo: the Rex group appears on Discord, pauses from the command palette, and returns when sharing resumes](docs/demo/preview.webp)](docs/demo/rexpresence.mp4)

[Download the demo](https://github.com/Luqueee/rexpresence/raw/refs/heads/main/docs/demo/rexpresence.mp4) (MP4, 1080p).

## Requirements

- Rex and the Discord desktop app.
- macOS on Apple silicon or Intel, Linux on ARM64 or x86-64, or Windows x64.
- The `rex` CLI on `PATH` for Linux and Windows. On macOS, rexpresence also looks inside Rex.app.

The default Discord application is built in; you do not need to create your own.

## Installation

### macOS with Homebrew

```sh
brew install luqueee/tap/rexpresence
```

### macOS or Linux without Homebrew

```sh
curl -fsSL --proto '=https' https://github.com/Luqueee/rexpresence/releases/latest/download/install.sh | sh
```

The installer verifies the release checksum and installs to `~/.local/bin/rexpresence`. Add `~/.local/bin` to your `PATH` if your shell cannot find it.

### Windows

```powershell
irm https://raw.githubusercontent.com/Luqueee/rexpresence/main/scripts/install.ps1 | iex
```

The installer places the binary under `%LOCALAPPDATA%\Programs\rexpresence`.

For manual installation, download the appropriate binary and `SHA256SUMS` from [GitHub Releases](https://github.com/Luqueee/rexpresence/releases).

## Get started

Open Rex and Discord, then start the watcher:

```sh
rexpresence -d
rexpresence status
```

The watcher runs in the background. `status` reports the group being watched and whether Discord accepted the activity. To run in the foreground instead, use `rexpresence run` and stop it with Ctrl+C.

On macOS, the default watcher follows the selected group, including groups on configured remote hosts reachable by the Rex CLI. To watch a specific group or remote host, see [Choose a group](#choose-a-group).

### Add the Rex menu

Run `rexpresence setup`, review the proposed changes and confirm with `yes`. Open the Rex command palette and search for:

- **Discord: Change Presence…** — pause, resume, choose custom text, or hide the current group.
- **Discord: Configure Card…** — choose a line layout, logo or timer; preview the result before applying it.

To remove the integration, run `rexpresence setup remove`. This does not stop the watcher or remove the login service. If your Rex config is symlinked, set `REX_CONFIG` to the real file first. For a manual setup or a release through v0.2.0, remove the unmarked `require("rexpresence")` yourself.

## Privacy

Group names are public by default. Tab and pane names are **not** included by default; enabling them can reveal paths, task names or other sensitive information. The automatic tool label does not publish command arguments.

Hide a group from the Rex menu with **Discord: Change Presence… → Don't share this group**. The entire activity is hidden for that group, including custom text. The setting is tied to the session ID and survives renames and restarts.

From the CLI, find the session ID with `rex ls --json` (or `rex -S HOST ls --json` for a remote host):

```sh
rexpresence group hide SESSION_ID
rexpresence group get SESSION_ID
rexpresence group show SESSION_ID
```

Allowing a group does not end a pause. Privacy settings belong to your OS account.

### Pause or change mode

```sh
rexpresence pause            # pause for 15 minutes
rexpresence pause 30m        # pause for a chosen duration
rexpresence mode remaining   # show the remaining time
rexpresence resume           # end a timed pause
rexpresence mode paused      # pause indefinitely
rexpresence mode custom "Reviewing a pull request"
rexpresence mode auto        # return to automatic activity
```

The command palette also provides pause, resume, automatic and custom modes. Custom text is public; do not include sensitive information.

## Customize the card

Each line can contain literal text and any of these placeholders:

| Placeholder | Value |
| --- | --- |
| `{tool}` | Current tool's public label |
| `{group}` | Rex group name |
| `{tab}` | Active tab name |
| `{pane}` | Focused pane name |
| `{project}` | Public project alias, if set |
| `{activity}` | Tool and, if set, project alias |

`{tab}` uses the tab's custom name. When Rex gives the tab an automatic `Window …` name, it uses the focused pane's reported title instead. If a placeholder has no value, the entire line is hidden.

Use the Rex menu for ready-made layouts or enter a custom template. From the CLI:

```sh
rexpresence card preview line2 '{group} · {tab} · {pane}'
rexpresence card set line2 '{group} · {tab} · {pane}'
rexpresence card get line2
rexpresence card reset line2
rexpresence card set timer off
```

Preview requires a running watcher and does not save or publish the proposed change. Fields are `line1`, `line2`, `logo` and `timer`. The default image is the [Rex icon](https://www.superlogical.com/rex-icon.png); a custom logo must be a public HTTPS image URL or a Discord asset key.

## Choose a group

On macOS, the default watcher follows the selected group. To pin one group instead, stop any running watcher and pass its name or ID:

```sh
rexpresence stop
rexpresence run -d -session NAME
```

To watch a remote server explicitly, use the same host as `rex -S HOST ls`:

```sh
rexpresence run -d -server HOST -session NAME
```

Use `-project "My project"` only if you want to make that alias public. The `-logo` and `-client-id` flags override the startup image and Discord application; `DISCORD_CLIENT_ID` also selects an application. Discord controls the application name shown on the card.

## Manage the watcher

```sh
rexpresence status
rexpresence stop
rexpresence install     # macOS: start at login
rexpresence uninstall   # macOS: remove the login service
rexpresence update
```

`install` configures and starts a macOS login service; `uninstall` removes it. `update` restarts a running watcher with default options, so restart it with your flags if needed. Run `rexpresence setup` again after updating if you use the Rex menu.

## Troubleshooting

- **No Discord activity:** keep Rex and the Discord desktop app open. Run `rexpresence doctor`, then `rexpresence status` to check the connections and activity state.
- **Wrong group or remote host:** check the selected group in Rex, or pin it with `-session` and `-server`. Verify that the host is reachable with `rex -S HOST ls`.
- **Missing card line:** a line is hidden when any placeholder in it has no value. Use `card preview` to inspect it before saving.
- **Command not found:** check the installation directory and your `PATH`. If multiple installations exist, `rexpresence doctor` reports which one takes precedence.
- **Menu missing or outdated:** rerun `rexpresence setup`; if it is already installed, check `rex config check` and reload the local Rex config.

## Development

Build with `go build -o rexpresence ./cmd/rexpresence`. See [CONTRIBUTING.md](CONTRIBUTING.md) for prerequisites, local checks and the release process.

## License and attribution

[BSD-4-Clause](LICENSE). This product includes software developed by the rexpresence contributors. rexpresence is an independent integration, not an official Rex or Discord product. The license does not grant rights to third-party icons or trademarks.
