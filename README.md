# flinstall

The FreeLFS installer (it erases the disk you pick) and its first-start helper. Written for FreeLFS; on other systems it is useful as an example.

Part of [FreeLFS](https://github.com/wasselnl77-hash/freelfs), an independent Linux distribution that ended in December 2026. This repository holds the code on its own,
with its history, for anyone who wants to use it or carry it on. The copy in the FreeLFS repository stays as it was in the last release.

## What is in here

| Folder | What |
|---|---|
| `flinstall` | the installer. wifi.c and wifi.h are copies from flsettings in [flde](https://github.com/wasselnl77-hash/flde) |
| `flsetup` | first start: choose the keyboard |

## Build

Needs:

- dbus-1, libcrypt
- `flui` (our toolkit): build and install [flui](https://github.com/wasselnl77-hash/flui) first.

```sh
cd flinstall
make
```

Builds in a clean Fedora 45 container. (Tested 2026-12-20.)

Most folders have their own README.

## State

Nobody maintains this full time. Issues and pull requests are welcome; if you want to take it over, open an issue.

## License

Apache License 2.0. Keep the [NOTICE](NOTICE) file if you redistribute it.
