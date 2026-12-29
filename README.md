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

## Verify a download yourself

The installer does this for you. To check a file by hand, use an empty folder.

1. Download the signed file list and its signature:

```sh
base=https://github.com/younessssssss/dotagent-releases/releases/latest/download
curl -fsSLO "$base/latest.json"
curl -fsSLO "$base/latest.json.sig"
```

2. Check the Ed25519 signature against the release key. It must print `Signature Verified Successfully`:

```sh
cat > release-key.pem <<'KEY'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAiTDQjKcC/zsqbO9P5n9t6qqWc761gfAAO0x7giruVq8=
-----END PUBLIC KEY-----
KEY
openssl base64 -d -A -in latest.json.sig -out latest.json.sig.bin
openssl pkeyutl -verify -pubin -inkey release-key.pem -rawin -in latest.json -sigfile latest.json.sig.bin
```

3. Download a package from the releases page into the same folder, then check that the signed list contains its SHA-256. It must print `OK`:

```sh
file=dotagent_0.1.1_amd64.deb   # the file you downloaded
sum=$(sha256sum "$file" | cut -d' ' -f1)
grep -qF "\"name\":\"$file\",\"sha256\":\"$sum\"" latest.json && echo OK || echo "DOES NOT MATCH: do not install"
```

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
