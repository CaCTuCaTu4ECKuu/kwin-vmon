# kwin-vmon

`kwin-vmon` is a CLI tool and interactive menu utility designed to easily manage virtual monitors in **KDE Wayland** desktop environments on Linux. It simplifies creating, starting, stopping, and configuring additional screens for streaming, virtual workspaces, or remote desktop sharing.

---

## Features

* **Interactive Terminal Menu & CLI**: Easily create, start, stop, restart, edit, or delete displays by simple selection lists or quick CLI subcommands.
* **Process Lifecycle Stability**: Integrates with systemd (`systemd-run --user`) to run virtual displays as transient user services. They remain active after you close the terminal, and fully belong to your user session.
* **Clean Wayland Output Cleanup**: Automatically runs `kscreen-doctor` to disable the display output device when stopped. This ensures the Wayland compositor detaches the screen and releases the layout cleanly.
* **State Auto-Healing**: Automatically recreates missing PID files by looking up matching running processes.
* **Orphaned Display Detection**: Detects and displays active virtual monitors that no longer have a profile configuration file, allowing you to stop and clean them up easily from the menu.
* **Localized Compatibility**: Automatically normalizes command translations to English (`LC_ALL=C.UTF-8`) to prevent script failures and print consistent CLI messages.

---

## Dependencies

Make sure you have the required packages installed:
* `krfb-virtualmonitor` (part of KDE Remote Frame Buffer)
* `kscreen-doctor` (KDE screen configuration CLI tool)
* `ss` (socket statistics, part of `iproute2`)
* `systemd`

### Fedora Install Example
```bash
sudo dnf install krfb kscreen iproute
```

### Arch Linux Install Example
```bash
sudo pacman -S krfb kscreen iproute2
```

---

## Installation

Clone the repository and place the script in your local executables path:

```bash
chmod +x kwin-vmon
mkdir -p ~/.local/bin
cp kwin-vmon ~/.local/bin/
```

Make sure `~/.local/bin` is in your system's `PATH` environment variable.

---

## Usage

### Interactive Menu
Simply run the script with no arguments to launch the interactive terminal menu:
```bash
kwin-vmon
```

### CLI Commands
You can also run actions directly from the terminal:
```bash
kwin-vmon list                  # List all profiles, active displays, and orphans
kwin-vmon create                # Create a new monitor profile interactively
kwin-vmon start <name>          # Start a virtual monitor
kwin-vmon stop <name>           # Stop a virtual monitor
kwin-vmon restart <name>        # Restart a virtual monitor
kwin-vmon edit <name>           # Edit profile settings
kwin-vmon delete <name>         # Delete a profile configuration
kwin-vmon outputs               # Show active KScreen outputs
kwin-vmon kill-all              # Terminate all vmon virtual monitors started by you
kwin-vmon help                  # Print usage help
```

---

## How It Works

1. Under the hood, `kwin-vmon` creates virtual screens using `krfb-virtualmonitor` with a prefix: `kwin-vmon-$name`.
2. The Wayland compositor registers the display as `Virtual-kwin-vmon-$name`.
3. When you run `stop` or `kill-all`, the utility tells KWin to disable the device:
   ```bash
   kscreen-doctor output.Virtual-kwin-vmon-$name.disable
   ```
4. This ensures KWin removes the virtual monitor cleanly and prevents VNC ports from being left open in a stale state.
