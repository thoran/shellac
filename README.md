# shellac

Generate .app bundles for launching and finding shell programs in iTerm.

`shellac` finds creates and finds named windows in iTerm by generating macOS applications.

Double-click an app to either bring into focus its existing iTerm window or create a new one running the command given. After a reboot, shellac can rediscover orphaned windows by searching scrollback for a marker, retitle them, then to be found again via window title.

## Installation

### Step 1

`shellac` requires Ruby and the `switches.rb` gem. Either explicitly install `switches.rb` like so:

```
gem install switches.rb
```

or if `switches.rb` is missing, then let `shellac` install it automatically the first time it is run.

### Step 2

Put `shellac` somehwere in your $PATH.

### Step 3

Searching window/tab contents requires `python3` with the `iterm2` package and iTerm's Python API enabled. To install all dependencies run:

```
shellac setup
```

This will install Homebrew (if needed), `python3` (if needed), and the `iterm2` Python package.

## Usage

### Subcommands

**setup** — Install all dependencies (Homebrew, python3, iterm2 Python package):

```
shellac setup
```

**init** — Create an example config file at `~/.config/shellac/default.json`:

```
shellac init
```

**build** — Build a single app:

```
shellac build --name "alpine" --command "alpine"
shellac build --name "Documents" --command "cd ~/Documents"
shellac build --name "logs" --command "tail -f /var/log/system.log"
```

**install** — Build all apps from the config file to `~/Applications/shellacs`, skipping any that already exist:

```
shellac install
```

**reinstall** — Remove all installed apps and rebuild from config:

```
shellac reinstall
```

### Options

```
-n, --name NAME        App name
-c, --command COMMAND  Shell command to run
-i, --icon PATH        Path to .icns icon file
-m, --marker MARKER    Marker to search for in scrollback after reboot
-o, --output DIR       Output directory
-h, --help             Show help
```

## Config file

`~/.config/shellac/default.json`

```json
[
  {"name": "alpine", "command": "alpine"},
  {"name": "Documents", "command": "cd ~/Documents"},
  {"name": "logs", "command": "tail -f /var/log/system.log"}
]
```

Each entry supports `name`, `command`, `icon`, and `marker`. If `marker` is omitted it defaults to `<name>>`— the app name with a `>` suffix, which avoids false positives from common words appearing in other windows.

## How it works

Each generated `.app` bundle contains a bash launcher script that runs a 3-step cascade:

1. **Title search** — Scan all iTerm sessions for a window titled `APP: <name>`. If found, select it and bring it to the front.
2. **Marker search** — If the title has been lost (e.g. after a reboot where iTerm restored sessions), use the iTerm2 Python API to search scrollback for the marker string. If found, activate the window, retitle it, and re-run the original command.
3. **Create new window** — If neither search finds a match, open a new iTerm window, set the title, and run the command.

## Version history

See [CHANGELOG](CHANGELOG).
