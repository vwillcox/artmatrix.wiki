This wiki covers what this fork adds to Pimoroni's Art Matrix firmware, and how to use each part. The fork's firmware is Pimoroni's v1.0.0 with a few changes. Pimoroni didn't make it and doesn't support it: report problems on [this fork's issues](https://github.com/vwillcox/artmatrix/issues), not to Pimoroni.

## Pages

| Page | What it covers |
|---|---|
| [[Display Control]] | `/display`: switch the panel off and on and set its brightness, from `curl` or Home Assistant |
| [[Plugin Repositories]] | Up to four more places to install plugins from: the settings page, `POST /repositories`, what `/index.json` now says, testing a repository of your own |
| [[Firmware Installer]] | `custom_install`, which puts the custom files on the board from the firmware-only `.uf2`: running it again, its backups, trying it on a computer |
| [[Board Scripts]] | `tools/backup_repos_files.sh` and `tools/deploy_repos_files.sh`, for copying the custom files to and from a board by USB |
| [[Function Reference]] | Every function this fork adds or changes, in `main.py`, `custom_install.py` and the web pages, and the settings you can tune |

## What's Different from Pimoroni's

- **Extra plugin repositories**, set under **Advanced settings > Plugin Repositories**. See [[Plugin Repositories]].
- **Display on and off** over the network, for home automation. See [[Display Control]].
- **Quicker start.** Wi-Fi starts joining before the splash screen. The clock is set from NTP before the plugins start, with quick retries just after joining, and resynced once a day.
- **Smoother switches.** The fade from one plugin to the next blends two still frames, so a slow plugin can't make it judder. Garbage collection runs only when memory runs out and at each switch.
- **Plugin lists only on request.** The lists are downloaded when the settings or install page asks for them, at most every 5 minutes, not at boot or on a timer.
- **A cleaner reboot.** The board leaves the Wi-Fi network before it resets, so it gets back on sooner.

## Installing

Download a `.uf2` from the [latest release](https://github.com/vwillcox/artmatrix/releases/latest) and drag it onto the board, the same way as Pimoroni's firmware. The firmware-only file keeps your Wi-Fi details, settings and plugins. The `-with-filesystem` file replaces them.

[Custom Firmware](https://github.com/vwillcox/artmatrix/blob/main/docs/custom-firmware.md) in the repository has the full steps, how to go back to Pimoroni's firmware, and how to lay out a plugin repository of your own.

## Drawing and Plugins

The fork doesn't change the drawing library, so `screen`, `image`, `brush` and their effects (`bloom`, `crt`, `synthwave` and the rest) are Pimoroni's. Each one is described in [picovector-micropython's `api/image.py`](https://github.com/pimoroni/picovector-micropython/blob/01e0b85c7539b6f43310cdaabb288e2fad1198be/api/image.py), at the version this firmware is built with. See also the [Badgeware docs](https://badgewa.re/docs) and Pimoroni's [plugin docs](https://github.com/vwillcox/artmatrix/blob/main/docs/plugins.md).
