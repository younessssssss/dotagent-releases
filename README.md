# dotagent downloads

Linux downloads of [Dotagent](https://lemotoriste.com) — a space for engineers and their AI agents, built for engineers who think. This repository holds releases only, no source code.

## Install

```sh
curl -fsSL https://github.com/younessssssss/dotagent-releases/releases/latest/download/install.sh | sh
```

By default, the installer performs a **user-level, zero-sudo, zero-FUSE**
install:

- **Desktop sessions** (`DISPLAY` or `WAYLAND_DISPLAY` set): installs
  `dotagent-desktop` and `dotagentd` into `~/.local/share/dotagent/app`, links
  `dotagent` and `dotagentd` in `~/.local/bin`, adds an app-menu entry and
  icon, updates `PATH` if needed, and starts the `systemd --user` service.
- **Headless machines** (no GUI session, or `--headless`): installs `dotagentd`
  only into `~/.local/bin`.

Pass `--system` if you prefer the distro package (`.deb` on Debian/Ubuntu,
pacman package on Arch) or `/usr/local/bin` for headless. Other options:
`--desktop`, `--headless`, `--yes`, `--json`.

Before installing anything, `install.sh` checks the release's signed list
(`latest.json`, Ed25519) against the public key built into the script, and each
download's SHA-256 against that list; it refuses anything that doesn't match.

## Files in each release

- `latest.json`, `latest.json.sig`: signed release manifest (Ed25519)
- `install.sh`: the one-line installer
- `dotagent-<version>-x86_64.tar.gz`: default user-level desktop bundle (zero-sudo, zero-FUSE)
- `dotagentd-<version>-x86_64.tar.gz`: headless `dotagentd` daemon bundle
- `dotagent_<version>_amd64.deb`: Debian, Ubuntu (22.04 and newer) system package (`--system`)
- `dotagent-bin-<version>-1-x86_64.pkg.tar.zst`: Arch Linux system package (`--system`)
- `dotagent-<version>-x86_64.AppImage`: portable AppImage (`DOTAGENT_INSTALL_KIND=appimage`)
- `THIRD-PARTY-LICENSES.txt`: the open-source code dotagent includes
- `SHA256SUMS`: SHA-256 checksums for all release files

dotagent is proprietary software; the open-source code it includes keeps its
own licences, listed in `THIRD-PARTY-LICENSES.txt`.
