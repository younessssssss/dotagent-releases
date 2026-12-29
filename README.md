# Dotagent

[Dotagent](https://lemotoriste.com) is a space for engineers and their AI agents.
It runs Claude Code, Codex, Antigravity, opencode and Cursor with one memory, one
`.agents` folder, a shared space and one vault across your machines.

This repository holds the Linux releases (x86_64, free beta) and the public issue tracker.

## Install

```sh
curl -fsSL https://github.com/younessssssss/dotagent-releases/releases/latest/download/install.sh | sh
```

- Installs to your home folder, with no `sudo`.
- Installs the desktop app and its background service, or the service alone on a server without a screen.
- Checks the release signature and the download's SHA-256 before installing. Needs OpenSSL 3 or newer.

For scripts and AI agents, add options after `sh -s --`:

```sh
curl -fsSL https://github.com/younessssssss/dotagent-releases/releases/latest/download/install.sh | sh -s -- --yes --json
```

Options: `--headless`, `--desktop`, `--system` (`.deb` or Arch package), `--yes`, `--json`.

`.deb`, Arch and AppImage files are on the [releases page](https://github.com/younessssssss/dotagent-releases/releases).

## Uninstall

Quit the desktop app, then run:

```sh
curl -fsSL https://github.com/younessssssss/dotagent-releases/releases/latest/download/install.sh | sh -s -- --uninstall
```

This removes the app and keeps your conversations and settings.

To also permanently erase local conversations, device identity and settings, add `--purge`.
It asks you to confirm first:

```sh
curl -fsSL https://github.com/younessssssss/dotagent-releases/releases/latest/download/install.sh | sh -s -- --uninstall --purge
```

- Both keep your `~/.agents` folder.
- If you set `DOTAGENT_BIN_DIR` or XDG paths when installing, use the same ones here.
- Installed a package? Run the uninstall command first, then `sudo apt remove dotagent` or `sudo pacman -R dotagent-bin`.

## Issues and feedback

[Open an issue](https://github.com/younessssssss/dotagent-releases/issues) or email contact@lemotoriste.com.
For a bug, include your Linux distribution, the Dotagent version and what you did just before it happened.
Issues are public: remove keys, private paths and private code first.

[Website](https://lemotoriste.com) | [Privacy](https://lemotoriste.com/privacy)
