Most of this fork's changes are in three files on the board's own storage, not in the firmware: `main.py`, `html/settings.html` and `html/install.html`. Pimoroni's firmware-only `.uf2` never touches the storage, so this fork's carries copies of the three files, and a small module, `custom_install`, puts them in place. It's frozen into the firmware, in [`modules/python/custom_install.py`](https://github.com/vwillcox/artmatrix/blob/main/modules/python/custom_install.py).

- [What It Does](#what-it-does)
- [Files on the Board](#files-on-the-board)
- [Checking What It Did](#checking-what-it-did)
- [Running It Again](#running-it-again)
- [Getting the Backups](#getting-the-backups)
- [How the Files Get into the Firmware](#how-the-files-get-into-the-firmware)
- [Trying It on a Computer](#trying-it-on-a-computer)
- [Functions](#functions)

## What It Does

`boot.py` calls `custom_install.install()` on every start, before `main.py` runs. It does its work once for each release:

1. If the firmware has no copies (`/rom/custom/main.txt` is missing), it stops.
2. If `/.custom-firmware/installed` already names this release, it stops. This is what it does on every start after the first.
3. For each file, the two pages first and `main.py` last:
   - a file that's already the same is left alone,
   - otherwise the board's own copy is kept in `/.custom-firmware/backup`, unless a backup of that file is there already,
   - then the new one is written, by way of a `.new` file renamed over the old one, so a power cut leaves the old one whole.
4. It writes this release's name into `/.custom-firmware/installed`.

`main.py` goes last so it's only swapped once the pages that go with it are in.

Nothing it does can stop the board starting. If anything goes wrong, it prints `custom firmware: install failed:` and the error, and the files already there carry on.

Because it works once for each release, a `main.py` you copy over by hand afterwards stays until you flash another release.

## Files on the Board

| File | |
|---|---|
| `/.custom-firmware/installed` | The release it last installed, as the build's name and date, like `v1.0.0-custom2 Sun Dec 13 08:40:46 UTC 2026`. |
| `/.custom-firmware/backup/main.py` | The board's `main.py` from before this firmware first replaced it. |
| `/.custom-firmware/backup/html/settings.html` | The same for the settings page. |
| `/.custom-firmware/backup/html/install.html` | The same for the install page. |

A backup is only made for a file that was there and was different, and it's never replaced, so it's always the first copy: usually Pimoroni's.

## Checking What It Did

```sh
uvx mpremote cat :.custom-firmware/installed
uvx mpremote ls :.custom-firmware/backup
```

It also prints a line to the board's console for each file it writes, like `custom firmware: installed /main.py`, but that's over before a USB connection is back after a reset, so the files above are the easier check.

## Running It Again

To put the release's files back, over ones you've changed by hand, take away its record and restart:

```sh
uvx mpremote rm :.custom-firmware/installed
uvx mpremote reset
```

The backups stay as they were.

## Getting the Backups

```sh
uvx mpremote cp -r :.custom-firmware/backup .
```

copies them into a `backup` folder on your computer. [Custom Firmware: Going Back](https://github.com/vwillcox/artmatrix/blob/main/docs/custom-firmware.md#going-back) shows how to put Pimoroni's files back with them. Remove `/.custom-firmware` as well when you go back, or the same release won't install its files when you come back to it:

```sh
uvx mpremote rm -r :.custom-firmware
```

## How the Files Get into the Firmware

When the firmware is built, `ci/micropython.sh` copies `firmware/main.py`, `firmware/html/settings.html` and `firmware/html/install.html` into `romfs/custom/`, and the build packs that folder into the firmware's read-only filesystem, which the board sees at `/rom`. `main.py` goes in as `main.txt`, or the build would compile it. `romfs/custom/` is made fresh by each build and isn't kept in git.

So a change to any of the three files reaches boards with the next release: no other step is needed.

## Trying It on a Computer

`SOURCE` and `ROOT` can be pointed at folders on your computer, so `install()` runs under ordinary Python too. It needs a `version` module, which the firmware build makes, so give it a stand-in:

```sh
mkdir -p try/rom/custom/html try/root/html try/stub
echo 'BUILD="v1.0.0-custom2"' > try/stub/version.py
echo 'DATE="test"' >> try/stub/version.py
cp firmware/main.py try/rom/custom/main.txt
cp firmware/html/settings.html firmware/html/install.html try/rom/custom/html/
echo 'the old main.py' > try/root/main.py

python3 - <<'EOF'
import os, sys
sys.path[:0] = ["try/stub", "modules/python"]
import custom_install
custom_install.SOURCE = os.path.abspath("try/rom/custom")
custom_install.ROOT = os.path.abspath("try/root")
custom_install.install()
EOF
```

from a clone of this repository. `try/root` then has the new files, `try/root/.custom-firmware/backup/main.py` has "the old main.py", and running it a second time does nothing.

## Functions

| Function | |
|---|---|
| `install()` | Does all of the above. Called by `boot.py`. |
| `build()` | This release's name and date from the frozen `version` module, as written to `/.custom-firmware/installed`. |
| `copy(src, dest)` | Copies a file 4 kB at a time, making any folders it needs, by way of `dest + ".new"`. |
| `same(a, b)` | `True` if two files hold the same bytes, read 4 kB at a time. |
| `make_dirs(path)` | Makes every folder above `path` that's missing. `path` starts with `/`. |
| `exists(path)` | `True` if a file or folder is there. |

| Setting | |
|---|---|
| `SOURCE` | Where the copies are: `/rom/custom`. |
| `ROOT` | Put in front of every path it writes, `""` on the board. |
| `FILES` | `(copy in SOURCE, where it goes)` pairs, in the order they're written. |
| `STATE` | `/.custom-firmware`. `RECORD` and `BACKUP` are `installed` and `backup` in it. |
| `CHUNK` | Bytes read at a time: 4096. |

To install another file this way, add it to `FILES`, before `main.txt`, and copy it into `romfs/custom/` in `ci/micropython.sh`.
