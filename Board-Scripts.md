Two scripts in [`tools/`](https://github.com/vwillcox/artmatrix/tree/main/tools) copy the custom firmware's three files, `main.py`, `html/settings.html` and `html/install.html`, from and to a board over USB. This is how the custom firmware is developed: a board running Pimoroni's v1.0.0 firmware takes the files with no reflashing.

They need [uv](https://docs.astral.sh/uv/), for `uvx mpremote`, and `curl`. Run them from anywhere in a clone of this repository.

## Settings

Both take these from the environment:

| Variable | |
|---|---|
| `ARTMATRIX_HOST` | **Needed.** The board's address on your network: the name you gave it in setup with `.local`, like `myart.local`, or its IP address. The scripts use it to check the board came back. |
| `ARTMATRIX_PORT` | The board's USB serial port, like `/dev/ttyACM0` on Linux or `COM5` on Windows. Leave it out and mpremote finds the board. |

## tools/backup_repos_files.sh

Copies the board's three files to this computer, into a new `board-backup-<date>-<time>/` folder at the top of the repository. It only reads: nothing is written to the board.

```sh
ARTMATRIX_HOST=myart.local tools/backup_repos_files.sh
```

It:

1. lists the board's files, and those in `html/`, so you can see what's there,
2. copies each file, printing `backed up main.py (… bytes)` or `FAILED to back up …`,
3. **always** resets the board, as mpremote interrupts what it was doing,
4. waits for the board's web page, up to about 75 seconds, then prints `board healthy: web page is up` and where the backup is, or `BOARD DID NOT COME BACK` and exits with 1.

## tools/deploy_repos_files.sh

Copies `firmware/main.py` and the two pages from this repository onto the board, replacing its own. Back up first.

```sh
ARTMATRIX_HOST=myart.local tools/deploy_repos_files.sh
```

It:

1. copies the two pages, then `main.py`, each with its own time limit, printing `copied …` or `FAILED to copy …`,
2. **always** resets the board,
3. waits for the board's web page, up to about 100 seconds, then prints `board healthy: web page is up`, or `BOARD DID NOT COME BACK` and exits with 1,
4. asks for `/index.json` and prints how many plugins it lists and the extra repositories, like `index.json: 72 plugins, repositories=[…]`.

A board with no lists cached yet says `0 plugins` here. That's not a fault: asking just started the download, and the next ask lists them.

## Undoing a Deploy

Copy the backup back the same way, from its folder:

```sh
cd board-backup-2026-12-13-0840
uvx mpremote cp main.py :main.py
uvx mpremote cp html/settings.html :html/settings.html
uvx mpremote cp html/install.html :html/install.html
uvx mpremote reset
```

## Trying a Change without Saving It

`mpremote run` runs a `main.py` from your computer in the board's memory, with nothing written to it. A reset puts back what's saved:

```sh
uvx mpremote run firmware/main.py
# Ctrl+C to stop, then
uvx mpremote reset
```

It takes over the display while it runs. The pages it serves are still the board's own copies, so try page changes with the deploy script.

## Copying the Files by Hand

Without the scripts, the steps are in [Custom Firmware: By Hand](https://github.com/vwillcox/artmatrix/blob/main/docs/custom-firmware.md#by-hand), for mpremote and Thonny.
