The custom firmware can install plugins from up to four repositories as well as Pimoroni's. Their plugins appear under **Discover more plugins** next to Pimoroni's, marked with the repository they come from, and install and update the same way.

- [From the Settings Page](#from-the-settings-page)
- [Addresses It Takes](#addresses-it-takes)
- [Over HTTP](#over-http)
- [What /index.json Says Now](#what-indexjson-says-now)
- [When the Lists Are Downloaded](#when-the-lists-are-downloaded)
- [Two Plugins with One Name](#two-plugins-with-one-name)
- [Files on the Board](#files-on-the-board)
- [Testing Your Own Repository](#testing-your-own-repository)

## From the Settings Page

1. Open `http://<name>.local`, the settings page, and go to **Advanced settings > Plugin Repositories**.
2. Enter one address per line, up to four, and press **Save**. The box then shows the addresses as the board saved them, tidied (see below), and the line beside **Save** says **Saved**, or why it couldn't save.
3. Press **Discover more plugins**. The new repository's plugins appear after a few seconds, each with "from owner/repository" under its author.

To take them all away, empty the box and press **Save**: it says **Saved, none**.

To try it, [vwillcox/artmatrix-my-plugins](https://github.com/vwillcox/artmatrix-my-plugins) has more than twenty plugins.

## Addresses It Takes

An address is the web folder that holds a repository's `index.json`, or its github.com page. The board tidies each one when it saves it:

| You enter | It saves |
|---|---|
| `https://github.com/you/your-plugins` | `https://raw.githubusercontent.com/you/your-plugins/refs/heads/main` |
| `https://github.com/you/your-plugins/tree/dev` | `https://raw.githubusercontent.com/you/your-plugins/refs/heads/dev` |
| `https://raw.githubusercontent.com/you/your-plugins/refs/heads/main/index.json` | `https://raw.githubusercontent.com/you/your-plugins/refs/heads/main` |
| `http://192.168.1.20:8000/plugins/` | `http://192.168.1.20:8000/plugins` |

- `https://` and `http://` both work, with a port or without.
- A trailing `/` or `/index.json` is taken off.
- A github.com page becomes its branch's raw files: `main`, unless the address names another branch with `/tree/<branch>`.
- **A branch with a `/` in its name**, like `feature/new`, isn't recognised from its github.com page. Give the raw address instead: `https://raw.githubusercontent.com/you/your-plugins/refs/heads/feature/new`.
- The same repository entered twice is kept once.

It refuses an address that:

- doesn't start with `https://` or `http://`,
- is over 200 characters,
- has a space, a quote, `<`, `>`, `\`, `?`, `#` or `%` in it, or any character outside plain ASCII,
- has a port that isn't a number from 1 to 65535, or no host.

## Over HTTP

### `POST /repositories`

Sets the whole list in one go. Send the addresses in a form field named `value`, one per line, URL-encoded (`application/x-www-form-urlencoded`) or as `multipart/form-data`. An empty `value` removes them all.

```sh
# one repository
curl -d 'value=https://github.com/vwillcox/artmatrix-my-plugins' http://<name>.local/repositories

# two: --data-urlencode turns the line break into %0A
curl --data-urlencode $'value=https://github.com/vwillcox/artmatrix-my-plugins\nhttps://github.com/you/your-plugins' \
     http://<name>.local/repositories

# none
curl -d 'value=' http://<name>.local/repositories
```

It answers `200` with the list as it was saved, tidied, as JSON:

```json
["https://raw.githubusercontent.com/vwillcox/artmatrix-my-plugins/refs/heads/main"]
```

Or `400 Bad Request` with a line of text, and nothing saved:

| Answer | Cause |
|---|---|
| `Not a repository address: <the line>` | One line isn't an address it takes. |
| `4 repositories at most` | More than four different addresses. |

Blank lines are skipped. The list replaces the previous one: there's no adding or removing a single repository, so send the ones to keep too.

### Reading the list

There's no `GET /repositories`. The list is in `repositories` in `GET /index.json` (below), and in the settings page's box.

### Installing and updating

These work as in Pimoroni's firmware, for any repository's plugins. The board looks up which repository a plugin is listed from, and downloads its files from there.

| Request | |
|---|---|
| `POST /install` | Form field `selected-plugin`: the plugin's folder name. Then `GET /install.json` for progress. |
| `POST /update?plugin=<folder>` | Updates an installed plugin from the repository it's now listed from. |

The board finds a plugin's repository in its cached lists, so ask for `/index.json` first. `/update` answers `404` for a plugin that isn't installed or isn't in them, and `/install` looks for one it can't find in Pimoroni's repository.

## What /index.json Says Now

`GET /index.json` is Pimoroni's index with the extra repositories' plugins added, and a few more fields:

| Field | |
|---|---|
| `plugins` | Folder name to display name, for every plugin in every list. |
| `details` | Folder name to `description`, `author`, `category` and `hash`, as each repository's `index.json` gives them. |
| `repositories` | The extra repositories' addresses, in order. Only there when there are some. |
| `source` | For each extra repository's plugin, its repository's position in `repositories`, from 0. Pimoroni's plugins aren't in it. Only there when `repositories` is. |
| `updating` | `true` while the board is downloading the lists. Ask again in a couple of seconds for the newer ones. |
| `offline` | `true` while the board isn't online. |
| `pending` | `true` when nothing is cached yet, as on a board's first start. `plugins` is empty. |

For example, trimmed:

```json
{
  "plugins": {"clock": "Clock", "my_plugin": "My Plugin"},
  "details": {"my_plugin": {"author": "Your Name", "description": "What it shows, in a line", "category": "Scenes", "hash": "1a2b3c4d5e6f"}},
  "repositories": ["https://raw.githubusercontent.com/you/your-plugins/refs/heads/main"],
  "source": {"my_plugin": 0},
  "updating": false,
  "offline": false
}
```

A plugin's thumbnail is `<its repository's address>/<folder>/thumbnail.png`, or Pimoroni's for theirs. The install page loads it from there in the browser.

## When the Lists Are Downloaded

Asking for `/index.json` is what downloads them, and the cached lists answer straight away meanwhile. Nothing is downloaded at boot or on a timer.

- A download starts when a page asks and the lists are more than **5 minutes** old, or **30 seconds** after one failed.
- Pimoroni's list comes first, then each extra repository's, one at a time, and never while a plugin is installing.
- A repository that can't be reached keeps its previous list, and only its plugins are missing if it never had one. A failure from Pimoroni's list makes the board check whether it's still online. One from an extra repository doesn't.
- Saving a different list of repositories means the next page to ask downloads them again, however recent the last download was.
- An extra repository's `index.json` over 64 kB, or one that isn't valid, is passed over.

The settings and install pages show what's cached at once, then draw again when `updating` turns `false`. They ask every 2 seconds, up to 10 times.

## Two Plugins with One Name

A plugin's folder name is what's installed under `/lib/plugins`, so one name means one plugin.

- If an extra repository has a plugin with the same folder name as one of Pimoroni's, Pimoroni's is the one listed, installed and updated.
- Between two extra repositories, the one higher in the list wins.
- An extra repository's folder names may only have letters, digits and underscores, up to 40 characters. Others are left out.

So a plugin's updates always come from one place.

## Files on the Board

| File | |
|---|---|
| `/repositories.json` | The saved list: `{"repositories": ["https://…", …]}`. Read at boot, except in setup mode. An address in it the board wouldn't take is skipped. |
| `/index-cache.json` | Pimoroni's list, as before. |
| `/index-cache-<8 hex digits>.json` | One extra repository's list. The name is a hash of its tidied address, so a cache is never read as another repository's. |

Saving a list deletes the caches of the repositories taken out of it. Pimoroni's firmware ignores all but `/index-cache.json`.

## Testing Your Own Repository

The layout is the same as [Pimoroni's artmatrix-plugins](https://github.com/pimoroni/artmatrix-plugins): `index.json` at the top, then a folder per plugin. [Custom Firmware: Making Your Own Repository](https://github.com/vwillcox/artmatrix/blob/main/docs/custom-firmware.md#making-your-own-repository) has the formats of `index.json` and `package.json`.

Because the board takes `http://` addresses with a port, you can try a repository from your computer before you put it on GitHub. In the repository's folder:

```sh
python3 -m http.server 8000
```

Then add `http://<your computer's IP address>:8000` on the settings page, and open **Discover more plugins**. Your computer's firewall has to let port 8000 in. Take the address out again when you've finished, or the board keeps trying it.

After you change `index.json`, the board has the new list the first time a page asks for it after the 5 minutes are up. Rebooting the board (**Reboot** on the settings page) clears them sooner. Saving the same list of repositories again doesn't.
