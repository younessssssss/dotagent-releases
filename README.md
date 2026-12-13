# dotagent downloads

Linux downloads of [dotagent](https://lemotoriste.com): run AI coding agents
on all your computers. This repository holds releases only, no source code.

## Install

```sh
curl -fsSL https://github.com/younessssssss/dotagent-releases/releases/latest/download/install.sh | sh
```

It installs the `.deb` on Debian and Ubuntu, the pacman package on Arch, and
the AppImage (with an app-menu entry) anywhere else. Before installing, it
checks the release's signed list (`latest.json`, Ed25519) against the key
built into the script, and each download's SHA-256 against that list; it
refuses anything that doesn't match.

## Files in each release

- `latest.json`, `latest.json.sig`: what the release has, signed
- `dotagent_<version>_amd64.deb`: Debian, Ubuntu (22.04 and newer)
- `dotagent-bin-<version>-1-x86_64.pkg.tar.zst`: Arch Linux
- `dotagent-<version>-x86_64.AppImage`: any other Linux
- `install.sh`: the one-line installer
- `THIRD-PARTY-LICENSES.txt`: the open-source code dotagent includes

dotagent is proprietary software; the open-source code it includes keeps its
own licences, listed in `THIRD-PARTY-LICENSES.txt`.
