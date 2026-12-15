`/display` switches the panel off and on and sets its brightness over the network: from a voice assistant at bedtime, a Home Assistant automation, or a script.

- [What Off Means](#what-off-means)
- [Reading the State](#reading-the-state)
- [Switching and Dimming](#switching-and-dimming)
- [Errors](#errors)
- [Examples](#examples)
- [Home Assistant](#home-assistant)

## What Off Means

Switched off, the panel and the ambient LEDs go dark and the plugins pause. Wi-Fi, the clock and the web pages keep running, so it can be switched straight back on.

- Switched back on, the plugin that was showing gets a whole turn, not what was left of it.
- **Off isn't saved.** A power cut or a reboot brings the board back on, so it never looks dead after one.
- **Brightness is saved**, the same as setting it on the settings page.
- Picking a brightness on the settings page while it's off switches it back on. Picking **Off** there leaves it off.

Use the board's address in place of `<name>.local`: the name you gave it in setup, with `.local`, or its IP address.

## Reading the State

```sh
curl http://<name>.local/display
```

```json
{"on": true, "brightness": 100}
```

`brightness` is the saved level, 0 to 100 (0 is **Off** on the settings page). `on` says whether it's switched on. While it's switched off, `brightness` is the level it comes back on at.

## Switching and Dimming

Send a `POST` with the settings in the address, after the `?`. Anything in the request body is ignored.

| Setting | Values |
|---|---|
| `on` | `1`, `true` or `on` to switch it on. `0`, `false` or `off` to switch it off. Capitals are fine. |
| `brightness` | `1` to `100`. Saves the level and switches it on, unless `on=0` comes with it. |

Give either one, or both:

| Request | What happens |
|---|---|
| `POST /display?on=0` | Off. The brightness is kept for later. |
| `POST /display?on=1` | On, at the saved brightness. If that's 0 (**Off** on the settings page), it's set to 100 first, as 0 can't mean on. |
| `POST /display?brightness=40` | Brightness saved as 40, and on. |
| `POST /display?brightness=40&on=0` | Brightness saved as 40, and it stays off: it comes on at 40 next time. |
| `POST /display?brightness=40&on=1` | The same as `brightness=40` alone. |

Every successful `POST` answers like `GET`, with the state it left the board in:

```json
{"on": false, "brightness": 40}
```

## Errors

Each one answers `400 Bad Request` with a line of text, and changes nothing:

| Answer | Cause |
|---|---|
| `Give on=1 or 0, or brightness=1 to 100` | Neither setting was given. |
| `on should be 1 or 0` | `on` was something else, like `on=maybe`. |
| `brightness should be 1 to 100` | `brightness` was 0, over 100, or not a whole number. Use `on=0` to switch it off. |

## Examples

```sh
# off for the night
curl -X POST 'http://<name>.local/display?on=0'

# on again in the morning, at the saved brightness
curl -X POST 'http://<name>.local/display?on=1'

# dim it to 20% for the evening
curl -X POST 'http://<name>.local/display?brightness=20'

# set tomorrow's brightness without waking it
curl -X POST 'http://<name>.local/display?brightness=80&on=0'

# is it on?
curl -s http://<name>.local/display | python3 -c 'import json, sys; print(json.load(sys.stdin)["on"])'
```

From Python on a computer, with [requests](https://requests.readthedocs.io/):

```python
import requests

BOARD = "http://<name>.local"

state = requests.post(f"{BOARD}/display", params={"on": 0}, timeout=5).json()
print(state)  # {'on': False, 'brightness': 100}
```

Keep the quotes round the address in a shell, or the `&` in `brightness=40&on=0` starts a second command.

## Home Assistant

Home Assistant often can't look up `.local` names, so these use an IP address: put in your board's. Give the board a fixed address in your router so it doesn't change.

### A switch

A [command line switch](https://www.home-assistant.io/integrations/switch.command_line/) shows the board's state and switches it, in `configuration.yaml`:

```yaml
command_line:
  - switch:
      name: Art Matrix
      unique_id: art_matrix_display
      command_on: "curl -s -X POST 'http://192.168.1.50/display?on=1'"
      command_off: "curl -s -X POST 'http://192.168.1.50/display?on=0'"
      command_state: "curl -s http://192.168.1.50/display"
      value_template: "{{ value_json.on }}"
```

### Actions for automations

[RESTful commands](https://www.home-assistant.io/integrations/rest_command/) give you actions to call from automations and scripts, including setting the brightness:

```yaml
rest_command:
  art_matrix_off:
    url: "http://192.168.1.50/display?on=0"
    method: post
  art_matrix_on:
    url: "http://192.168.1.50/display?on=1"
    method: post
  art_matrix_brightness:
    url: "http://192.168.1.50/display?brightness={{ level }}"
    method: post
```

For example, off at bedtime and on again at 7, dimmer at night:

```yaml
automation:
  - alias: Art Matrix off at bedtime
    triggers:
      - trigger: time
        at: "23:00:00"
    actions:
      - action: rest_command.art_matrix_off

  - alias: Art Matrix on in the morning
    triggers:
      - trigger: time
        at: "07:00:00"
    actions:
      - action: rest_command.art_matrix_brightness
        data:
          level: 60
```

## How It Works

[[Function Reference]] has the details: `device_display()` answers the requests, `set_display()` does the switching, and `draw()` pauses the plugins while it's off.
