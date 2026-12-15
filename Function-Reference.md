Every function this fork adds to Pimoroni's v1.0.0 firmware, or changes, with what it does and when it runs. It's for anyone changing the firmware: to use the features, start with [[Display Control]] and [[Plugin Repositories]].

The functions are in [`firmware/main.py`](https://github.com/vwillcox/artmatrix/blob/main/firmware/main.py), except where it says. None of them is offered to plugins as a builtin: a plugin or script reaches the features through the web endpoints like anything else.

- [Display](#display)
- [Plugin Repositories](#plugin-repositories)
- [Downloading the Plugin Lists](#downloading-the-plugin-lists)
- [Installing Plugins](#installing-plugins)
- [Clock and Connection](#clock-and-connection)
- [Drawing](#drawing)
- [Rebooting](#rebooting)
- [Boot](#boot)
- [Settings You Can Tune](#settings-you-can-tune)
- [The Web Pages](#the-web-pages)
- [The Firmware Installer](#the-firmware-installer)

## Display

### `set_display(on)`

**New.** Switches the panel off (`on=False`) or on (`on=True`). On shows `config.brightness`, off sets the panel's brightness to 0. It doesn't save anything: the on/off state lives in the global `display_on`, which starts `True` at every boot.

Switching on from off sets `last_changed` to now, so the plugin showing gets a whole turn rather than what was left of it when it went off.

```python
set_display(False)  # dark, plugins paused
set_display(True)   # back at the saved brightness
```

### `device_display(request)`

**New.** The `/display` route, `GET` and `POST`. `GET` answers with `display_status()`. `POST` reads `on` and `brightness` from the query string:

- `on` goes through `SWITCH_VALUES`: `1`, `true`, `on`, `0`, `false`, `off`, any case. Missing means on.
- `brightness` must be a whole number from 1 to 100. It's saved to `config.brightness` with `write_config()`.
- `on` with no `brightness`, while `config.brightness` is 0, saves 100 first.
- Then `set_display(on)`, and it answers with `display_status()`.

Bad input answers `400` with a line of text, changing nothing. [[Display Control]] has every case.

### `display_status()`

**New.** The `(body, status, content type)` both `/display` answers end with: `{"on": display_on, "brightness": config.brightness}` as JSON, `200`.

### `SWITCH_VALUES`

**New.** The dictionary of words `on=` takes, to `True` or `False`.

### `device_brightness(request)` (changed)

The `/brightness` route the settings page's slider uses. It now ends with `set_display(display_on or config.brightness > 0)` in place of setting the panel directly, so a level picked while the panel is off switches it on, and **Off** keeps it off.

## Plugin Repositories

An extra repository is kept as a tuple, `(url, host, port, use_tls, base, cache)`: its tidied address, the host and port to connect to, whether to use TLS, the path of its folder on that host, and its cache file. The list of them is the global `extra_repos`.

### `parse_repo(url)`

**New.** Reads an address someone typed, and returns `(url, host, port, use_tls, base)`, or `None` if it isn't an address the board takes. `port` is `None` when the address has none. [Plugin Repositories: Addresses It Takes](Plugin-Repositories#addresses-it-takes) lists the rules.

```python
parse_repo("https://github.com/you/your-plugins/tree/dev")
# ('https://raw.githubusercontent.com/you/your-plugins/refs/heads/dev',
#  'raw.githubusercontent.com', None, True, '/you/your-plugins/refs/heads/dev')

parse_repo("http://192.168.1.20:8000/plugins/")
# ('http://192.168.1.20:8000/plugins', '192.168.1.20', 8000, False, '/plugins')

parse_repo("https://example.com/my plugins")
# None: it has a space
```

It's safe to feed anything: the address goes into request lines and the web pages, so anything outside plain characters is refused rather than escaped.

### `repo_cache(url)`

**New.** The cache file for a repository's `index.json`: `/index-cache-<8 hex digits>.json`, from a djb2 hash of its tidied address. The same address always gets the same file, and two addresses never share one in practice, so one repository's cache is never read as another's.

```python
repo_cache("https://raw.githubusercontent.com/vwillcox/artmatrix-my-plugins/refs/heads/main")
# '/index-cache-f15af94d.json'
```

### `set_repositories(urls)`

**New.** Makes `urls`, a list of addresses, the extra repositories from now on:

- each goes through `parse_repo()`, and one it refuses, or a repeat, or any past `REPOS_MAX`, is dropped without a word,
- if the list differs from before, `indexes_at` is set to `None`, so the next page to ask downloads the lists,
- every `/index-cache-*.json` not belonging to one of them is deleted, except a `.part` file while a download is running.

It doesn't save the list: `plugin_repositories()` does that.

### `load_repositories()`

**New.** Reads `/repositories.json` and hands its list to `set_repositories()`. A missing or damaged file means no extra repositories. Called once at boot, after the Wi-Fi join, and not in setup mode.

### `plugin_repositories(request)`

**New.** The `POST /repositories` route. Takes the form field `value`, one address per line, skips blank lines, and checks each with `parse_repo()`. One it refuses answers `400 Not a repository address: <line>`, and more than `REPOS_MAX` answers `400`, both saving nothing. Otherwise it writes `{"repositories": [...]}` to `/repositories.json`, calls `set_repositories()`, and answers with the tidied list as JSON.

### `valid_plugin_name(plugin)`

**New.** `True` for a folder name an extra repository's plugin may have: a string of 1 to 40 letters, digits and underscores (`PLUGIN_NAME_CHARS`). The name becomes a folder under `/lib/plugins` and goes into URLs and pages unescaped, so others are left out of the lists.

### `extra_indexes()`

**New.** A generator over each extra repository's cached index that reads, yielding `(position, plugins, details)`: its place in `extra_repos`, its `plugins` dictionary and its `details` dictionary (empty if it has none). A cache that's missing, over `REPO_INDEX_MAX`, not JSON, or the wrong shape is passed over.

```python
for n, plugins, details in extra_indexes():
    print(extra_repos[n][0], len(plugins), "plugins")
```

### `add_extra_plugins(index)`

**New.** Adds the extra repositories' plugins to `index`, Pimoroni's index as loaded from `/index-cache.json`, in place. For each plugin with a valid folder name and a string display name that isn't in the index already, it adds the name to `plugins` and its details to `details`, and notes the repository's position in a new `source` dictionary. It also adds `repositories`, the addresses. With no extra repositories it leaves the index alone.

Pimoroni's plugins come first, then each repository's in order, so a folder name already listed is never replaced: a plugin's updates always come from one place.

### `find_plugin(plugin)`

**New.** Where a plugin comes from: `(display name, repository)`. The repository is the `extra_repos` tuple it's listed in, or `None` for Pimoroni's. Returns `(None, None)` for a plugin in no cached list, or if Pimoroni's isn't cached. It looks in the same order as `add_extra_plugins()`, so it always agrees with what the pages show.

```python
name, repo = find_plugin("my_plugin")
# ("My Plugin", ("https://raw.githubusercontent.com/you/your-plugins/refs/heads/main", "raw.githubusercontent.com", None, True, "/you/your-plugins/refs/heads/main", "/index-cache-75742152.json"))
```

Used by `install_page()` and `update_plugin()` in place of reading `/index-cache.json` directly.

### `device_settings(request)` (changed)

The settings page route. It now also passes `repositories`, the extra repositories' addresses one per line, for the page's box.

## Downloading the Plugin Lists

Pimoroni's firmware downloaded its index at boot and every 15 minutes, in `watch_connection()`. This fork downloads the lists only when a page asks, with these globals:

| Global | |
|---|---|
| `indexes_busy` | `True` while `download_indexes()` runs. |
| `indexes_at` | When the last download started, by `time.time()`. `None` means due now. |
| `index_failed` | Set when Pimoroni's list fails, for `watch_connection()` to check the internet. |

### `refresh_indexes()`

**New.** Starts `download_indexes()` as a task, unless it's running already, the board isn't online, or the last one started less than `INDEX_FRESH` seconds ago. A clock that's been set back counts as due, not as fresh for years. Called by `serve_index()` on every `GET /index.json`.

### `download_indexes()`

**New, async.** Downloads Pimoroni's `index.json` into `/index-cache.json`, then each extra repository's into its cache, one connection at a time. Before each, it waits while a plugin is installing. A failed download leaves that cache as it was, prints `plugin list failed:`, and sets `indexes_at` so a page asking `INDEX_RETRY` seconds later tries again. Only Pimoroni's failing sets `index_failed`. `indexes_busy` is cleared however it ends.

### `serve_index(request)` (changed)

`GET /index.json`. It now calls `refresh_indexes()` first, adds the extra repositories with `add_extra_plugins()`, and sets `updating` to `indexes_busy`. It answers in bytes, so `Content-Length` counts the bytes of a non-ASCII name like Bézier, not its characters.

## Installing Plugins

### `install_plugin(plugin, repo=None)` (changed)

**Async.** Installs or updates a plugin. `repo` is new: an `extra_repos` tuple from `find_plugin()`, to download from that repository's host and folder, or `None` for Pimoroni's as before. Everything else about installing is unchanged.

### `install_page(request)` and `update_plugin(request)` (changed)

`POST /install` and `POST /update?plugin=`. Both now find the plugin and its repository with `find_plugin()` and pass the repository to `install_plugin()`.

## Clock and Connection

| Global | |
|---|---|
| `time_sync_at` | When the clock is next due a sync, in `time.ticks_ms()`. |
| `time_sync_failures` | The syncs that have failed in a row. |

### `sync_time()` (changed)

Sets the clock from NTP, and returns `None` once synced or the error. Now:

- After a failure, it looks the NTP pool up afresh each time, for another server, rather than reusing the cached address, which could be one that's stopped answering.
- It schedules the next sync: `RESYNC_INTERVAL` (a day) after a success, or the next of `CHECK_DELAYS` after a failure.

### `set_connection(state)` (changed)

Now also, when the board comes online while NTP is still failing, restarts the clock's retries from the quick end of `CHECK_DELAYS`, straight away.

### `watch_connection()` (changed)

**Async.** No longer downloads the index. It now:

- checks the internet with NTP when `index_failed` says Pimoroni's list failed,
- syncs the clock while online whenever `time_sync_at` comes round,
- probes GitHub with a `HEAD` request when NTP fails, not a download of the index.

## Drawing

### `start_transition()` (changed)

Moves on to the next plugin. When the move fades, it now draws the incoming plugin once, notes `incoming_blank`, a `sample()` of its surface from before it drew, and only then starts the fade's clock, so a slow first draw isn't over part of the fade unseen. The outgoing plugin no longer runs during a fade: its last frame holds still.

### `draw()` (changed)

**Async.** The main drawing loop. Two changes:

- **While the display is off**, it runs no plugins. It flips the frame showing every 250 ms, which is what takes a new brightness to the panel, and goes round again.
- **During a fade**, it blends the two still frames, calling the incoming plugin again only while its surface still matches `incoming_blank`, for a plugin whose frame limiter skipped its first draw.

The globals `fade_animate_prev`, `frame_ms`, `FRAME_BUDGET_MS`, `prev_plugin` and `prev_slot` are gone.

## Rebooting

### `reboot(_timer=None)`

**New.** Leaves the Wi-Fi network, waits 300 ms, and resets the board. An access point still holding the old association took 8.6 s to let the board back on, against 2.9 s after a clean leave. `device_reboot()`, `POST /reboot`, now calls it from its one-shot timer in place of `machine.reset()`.

## Boot

Not functions, but the start has changed:

- The settings file is read (restored from `/defaults/config.py` if it's missing or damaged) and `setup_mode` decided **before** the splash screen, where Pimoroni's did it after.
- `wifi.connect()` starts joining before the splash, so the splash's 1.35 s comes off the wait for Wi-Fi.
- `gc.threshold(-1)` straight after the splash: no garbage collection threshold. It collects when memory runs out and at each plugin switch.
- After the join, `sync_time()` gets up to `BOOT_SYNC_TRIES` goes, stopping early if DNS is down.
- `load_repositories()` runs just before the connection watcher starts.

## Settings You Can Tune

Constants near the top of `main.py`:

| Name | Value | |
|---|---|---|
| `CHECK_DELAYS` | `(5, 15, 60, 120, 300, 900)` | Seconds between internet checks while there's Wi-Fi but no internet, and between failed clock syncs. Pimoroni's starts at 60. |
| `BOOT_SYNC_TRIES` | `4` | NTP tries at boot before the plugins start without the time. |
| `RESYNC_INTERVAL` | `24 * 60 * 60` | Seconds between clock syncs once it's set. |
| `INDEX_FRESH` | `5 * 60` | Seconds after a download of the lists before a page asking gets them downloaded again. Replaces `INDEX_INTERVAL`. |
| `INDEX_RETRY` | `30` | Seconds after a failed download before a page asking retries it. |
| `REPOS_FILE` | `"/repositories.json"` | Where the extra repositories are saved. |
| `REPOS_MAX` | `4` | Extra repositories at most. |
| `REPO_INDEX_MAX` | `64 * 1024` | An extra repository's cached index bigger than this, in bytes, is skipped. |
| `PLUGIN_NAME_CHARS` | letters, digits, `_` | Characters an extra repository's folder names may have. |

## The Web Pages

### install.html

| Function | |
|---|---|
| `repository(plugin)` | **New.** The address of the extra repository a plugin is from, from `/index.json`'s `repositories` and `source`, or `null` for Pimoroni's. Used for its thumbnail's address and its "from" line. |
| `repositoryLabel(url)` | **New.** A short name for a repository: `owner/repo` for one on GitHub, its host otherwise. Shown as "from owner/repo" under a plugin's author. |
| `loadIndex(attempt)` | **Changed.** Shows the cached lists at once, and while `updating` is `true` asks again every 2 seconds, up to 10 times, drawing again when they've arrived. |

### settings.html

| Function | |
|---|---|
| `awaitIndex(attempt)` | **New.** While `/index.json` says `updating`, asks again every 2 seconds, up to 10 times, then redraws the plugin list for any new **Update** buttons. Called by `loadPluginList()`. |
| **Save** under Plugin Repositories | **New.** Sends the box to `POST /repositories`, then shows the tidied list it answers with, or its error. |

The **Firmware** section's releases link now goes to this fork's releases.

## The Firmware Installer

`custom_install.py`'s functions, `install()`, `build()`, `copy()`, `same()`, `make_dirs()` and `exists()`, are on [[Firmware Installer]].
