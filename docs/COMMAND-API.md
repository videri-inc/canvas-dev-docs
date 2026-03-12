# Canvas Command API

This document describes the base command API for push messages and responses used by Videri canvases. It covers the commands listed in this document directly, as well as the `demo_command` pass-through, which gives access to the full set of device commands defined in [DEMO-COMMANDS.md](DEMO-COMMANDS.md) and [DEMO-COMMAND-JSON-DEFINITIONS.md](DEMO-COMMAND-JSON-DEFINITIONS.md).

## Command Format

Each command is a JSON object with the following fields:

| Field | Description |
|---|---|
| `name` | The command name. If set to `demo_command`, the actual command string is in `params.arg` |
| `uuid` | A random UUID used to match a response to its originating command |
| `params` | JSON object of command parameters (see below) |

### `params` fields

| Field | Description |
|---|---|
| `respond` | Optional, non-demo commands only. Set to `false` to suppress the canvas response |
| `user_id` | Optional. VLE user ID of the user who sent the command, used for audit trail |

Additional fields are command-specific (see [Per-Command Definitions](#per-command-definitions) below).

---

## Per-Command Definitions

Additional `params` fields for each command:

### `demo_command`
Wraps any canvas command string (from [DEMO-COMMANDS.md](DEMO-COMMANDS.md)) - more details of possible JSON values are listed in  [DEMO-COMMAND-JSON-DEFINITIONS.md](DEMO-COMMAND-JSON-DEFINITIONS.md).

| Field | Description |
|---|---|
| `arg` | The canvas command string (e.g. `"set_brightness:=200"`) |
| `bypass` | Optional. Set to `true` to suppress the canvas response to this demo command |

### `ops_start_app`
| Field | Description |
|---|---|
| `package_name` | Android package name to launch |

### `ops_get_settings`
| Field | Description |
|---|---|
| `whitelist` | Optional. Array of setting keys to return |
| `blacklist` | Optional. Array of setting keys to exclude |

### `ops_set_settings`
| Field | Description |
|---|---|
| `system_properties` | JSON object of canvas settings to apply |

### `ops_get_media_files`
No additional params. Requests the list of cached media files.

### `ops_get_installed_packages`
No additional params.

### `ops_install_package`
| Field | Description |
|---|---|
| `url` | URL of the APK to install |

### `ops_uninstall_package`
| Field | Description |
|---|---|
| `package_name` | Android package name to uninstall |
| `delete_data` | Set to `true` to also delete the package's private data |

### `ops_get_firmware_info`
No additional params.

### `ops_install_firmware`
| Field | Description |
|---|---|
| `file` | Local file path of the firmware archive to install |
| `force` | Optional. Set to `true` to skip firmware archive validation before install |

### `ops_download_firmware`
| Field | Description |
|---|---|
| `url` | URL of the firmware to download |
| `install` | Optional. Set to `true` to install immediately after download |

### `update_notifications`
| Field | Description |
|---|---|
| `events` | JSON array of metric/event key strings the canvas should stream to the backend in real time (e.g. `["download.*"]`, `["metrics.*"]`, `["screenshot"]`, `["wifi_networks"]`) |

### `info_updated`
No additional params. Notifies the canvas that its player model has been updated.

### `ops_connect_to_network`
| Field | Description |
|---|---|
| `ssid` | SSID to connect to |
| `password` | Optional. WiFi password |
| `configure` | Optional. Set to `true` to configure the SSID before connecting |
| `disable_others` | Optional. Set to `true` to force connection to this SSID (not persistent) |
| `forget_others` | Optional. Set to `true` to remove all other saved SSID configs |
| `security_type` | Optional. One of: `PSK`, `WEP`, `EAP`, `OPEN` |

### `save_asset`
Downloads a demo asset. Has many keys — see the demo asset API for details.

### `show_asset`
Displays a demo asset. Has many keys — see the demo asset API for details.

### `clear_display`
No additional params. Displays the Videri logo.

### `show_ad`
No additional params. In `edge` mode, triggers the canvas to immediately check the schedule URL.

### `delete_assets`
| Field | Description |
|---|---|
| `asset_ids` | JSON array of asset ID strings corresponding to demo content |
| `asset_type` | Type of asset (e.g. `video`, `image`) |

---

## Response Format

Responses are sent as a JSON object with the following top-level fields:

| Field | Description |
|---|---|
| `api_version` | API version |
| `message_id` | A random UUID fingerprinting this response message |
| `player_id` | The canvas player ID |
| `responses` | JSON array of response objects (see below) |

Each entry in the `responses` array has the following fields:

| Field | Description |
|---|---|
| `name` | Command name (informational) |
| `uuid` | Matches the `uuid` of the originating command |
| `params` | Response parameters (see below) |

### `params` fields

| Field | Description |
|---|---|
| `response_code` | Result code (see values below) |
| `message` | Human-readable success message (success responses only) |
| `error_msg` | Human-readable error description (error responses only) |
| `error_type` | Error type (error responses only, see values below) |

Additional fields are response-specific (see [Per-Response Definitions](#per-response-definitions) below).

A command is only considered complete when `SUCCESS` or `ERROR` is received, or a timeout occurs.

### `response_code` values

| Value | Description |
|---|---|
| `SUCCESS` | Command completed successfully |
| `ERROR` | Command failed |
| `ACK` | Acknowledged — may take a while to complete |
| `DOWNLOADING` | Asset download in progress |
| `DOWNLOAD_SUCCESS` | Asset download completed |
| `INSTALLING` | Install in progress |

### `error_type` values

`UNSPECIFIED`, `DOWNLOAD`, `INSTALL`, `UNINSTALL`, `TIMEOUT`, `UNHANDLED_EXCEPTION`

### Intermediary responses

These are sent before the final `SUCCESS` or `ERROR`:

| Code | Extra params |
|---|---|
| `ACK` | None. Sent when completion may take a while |
| `DOWNLOADING` | `asset_id` — ID of the asset starting download |
| `DOWNLOAD_SUCCESS` | `asset_id` — ID of the successfully downloaded asset |
| `INSTALLING` | `file_name` — file being installed; `percent_done` — percentage complete (used for firmware) |

---

## Per-Response Definitions

Additional `params` fields returned by each command's response:

### `demo_command`
| Field | Description |
|---|---|
| `message_json` | JSON object for demo command responses — contains the same values as the `params` object, but scoped to the demo response (allows pass-through to the portal) |

### `ops_get_media_files`
| Field | Description |
|---|---|
| `sd1` | JSON object describing cached files on the main storage (see structure below) |
| `sd2` | Same structure for external storage (no longer used) |

`sd1` file/directory object:

| Field | Description |
|---|---|
| `name` | File or directory name |
| `type` | `"file"` or `"dir"` |
| `size_bytes` | File size in bytes (files only) |
| `files` | Array of nested file objects (directories only) |

### `ops_get_installed_packages`
| Field | Description |
|---|---|
| `packages` | Array of package objects |

Each package object:

| Field | Description |
|---|---|
| `package` | Package name |
| `name` | Marketing/display name |
| `version_name` | Version name from manifest |
| `version_code` | Version code from manifest |
| `installed` | Unix timestamp (ms) when the package was installed |
| `updated` | Unix timestamp (ms) when the package was last updated |
| `can_launch` | `true` if the package has a launch intent |

### `ops_uninstall_package`
| Field | Description |
|---|---|
| `package_name` | Package name that was (or was attempted to be) uninstalled |
| `error_code` | Uninstall error code returned by the OS |

### `ops_install_package`
| Field | Description |
|---|---|
| `package_name` | Package name that was installed or attempted |
| `error_code` | Error code returned by the OS |

### `ops_get_firmware_info`
| Field | Description |
|---|---|
| `incremental_version` | Incremental build version |
| `release_version` | Release version string |
| `build_id` | Build ID |
| `build_type` | Build type (e.g. `release`, `debug`) |
| `mac_address` | Device MAC address |
| `part_number` | Hardware part number |
| `hwinfo` | Hardware info string |

### `ops_get_settings`
Returns a `system_properties` JSON object with the following keys (all optional):

| Field | Description |
|---|---|
| `turn_on_time` | HHmm time to turn the screen on |
| `turn_off_time` | HHmm time to turn the screen off |
| `auto_on_off_enabled` | `true` / `false` |
| `timezone` | Current timezone string |
| `available_timezones` | Array of timezone strings supported by the canvas |
| `daily_reboot_time` | HHmm time for automatic daily reboot |
| `daily_reboot_enabled` | `true` / `false` |
| `display_on` | `true` if the screen is currently on |
| `current_hdmi_resolution` | Current HDMI resolution |
| `brightness` | Current brightness setting (0–255) |
| `auto_brightness_enabled` | `true` / `false` |
| `android_id` | Unique Android ID (changes on factory reset) |
| `custom_logo` | `true` if a custom logo is active |
| `storage_target_free_percent` | Target free storage percentage |
| `storage_max_percent` | Used storage threshold that triggers cache clearing |
| `color_table_offsets` | JSON object with `r`, `g`, `b` integer colour offsets |
| `color_saturation` | Display saturation setting (0–100) |
| `gamma` | Gamma setting (integer, DPC-3xx only) |

### `delete_assets`
| Field | Description |
|---|---|
| `error_details` | Array of objects, each with `error_name`: `"MISSING_ASSET"` or `"NO_PERMISSION"` |

---

## Examples

### `ops_get_settings`
```json
{
  "name": "ops_get_settings",
  "uuid": "104016b6-4759-47fb-82fe-322687daf173",
  "params": {
    "user_id": "6",
    "api_version": 1,
    "command": "ops_get_settings",
    "player_id": 11783
  }
}
```

### `ops_set_settings`
```json
{
  "name": "ops_set_settings",
  "uuid": "93f44813-8a7d-47dc-9c21-d36f2c6fb7a8",
  "params": {
    "user_id": "6",
    "api_version": 1,
    "command": "ops_set_settings",
    "player_id": 11783,
    "system_properties": {
      "brightness": 160,
      "color_saturation": 60
    }
  }
}
```

### `ops_install_package`
```json
{
  "name": "ops_install_package",
  "uuid": "cd3d61c4-351a-4742-8c30-d645faa61b8b",
  "params": {
    "user_id": "6146e4b0-b78b-4fd3-be3b-554ba8286b9b",
    "api_version": 1,
    "command": "ops_install_package",
    "player_id": 67079,
    "url": "https://videri.s3.amazonaws.com/qa/library/content/334358.content.apk"
  }
}
```

### `ops_start_app`
```json
{
  "name": "ops_start_app",
  "uuid": "dd4361df-f6f7-4113-9f85-5beab885f968",
  "params": {
    "user_id": "6146e4b0-b78b-4fd3-be3b-554ba8286b9b",
    "api_version": 1,
    "command": "ops_start_app",
    "player_id": 67079,
    "package_name": "com.example.androidlifecycletest"
  }
}
```

### `ops_uninstall_package`
```json
{
  "name": "ops_uninstall_package",
  "uuid": "c02d6a6d-1f3e-49c7-b2df-b3695e015224",
  "params": {
    "user_id": "6146e4b0-b78b-4fd3-be3b-554ba8286b9b",
    "api_version": 1,
    "command": "ops_uninstall_package",
    "player_id": 67079,
    "package_name": "com.example.androidlifecycletest",
    "delete_data": true
  }
}
```

### `ops_connect_to_network`
```json
{
  "name": "ops_connect_to_network",
  "uuid": "a8401dbd-5c0c-4cd1-962b-09db34c82f2d",
  "params": {
    "user_id": "6146e4b0-b78b-4fd3-be3b-554ba8286b9b",
    "api_version": 1,
    "command": "ops_connect_to_network",
    "player_id": 67079,
    "ssid": "some_ssid",
    "password": "some_password",
    "configure": true,
    "disable_others": true
  }
}
```

### `ops_install_firmware`
```json
{
  "name": "ops_install_firmware",
  "uuid": "ae0a1f11-b41b-4f4f-9184-0c6cbee2b3b8",
  "params": {
    "user_id": "6146e4b0-b78b-4fd3-be3b-554ba8286b9b",
    "api_version": 1,
    "command": "ops_install_firmware",
    "player_id": 67079,
    "file": "/storage/emulated/0/icanvas/firmware/dpc4xx-m6.0.1_wis0.0.1_vle1.8.21.3383-ota.zip"
  }
}
```

### `update_notifications` — download events
```json
{
  "name": "update_notifications",
  "uuid": "541e82e4-1615-4e8c-a6c9-4991740d99b8",
  "params": {
    "events": ["download.*"],
    "respond": false
  }
}
```

### `update_notifications` — metrics
```json
{
  "name": "update_notifications",
  "uuid": "f3f81abd-9614-449f-ab96-6ef03efc2d55",
  "params": {
    "events": ["download.*", "metrics.*"],
    "respond": false
  }
}
```

### `demo_command` — `set_brightness:=200`
```json
{
  "name": "demo_command",
  "uuid": "824c58a1-6cc6-4bfd-8d29-37b032cb78e1",
  "params": {
    "user_id": "6146e4b0-b78b-4fd3-be3b-554ba8286b9b",
    "api_version": 1,
    "command": "demo_command",
    "player_id": 67079,
    "arg": "set_brightness:=200"
  }
}
```

### `demo_command` — `set_orientation:=reverse_landscape`
```json
{
  "name": "demo_command",
  "uuid": "a68bd301-d268-4997-86eb-9b0fd546c075",
  "params": {
    "user_id": "6146e4b0-b78b-4fd3-be3b-554ba8286b9b",
    "api_version": 1,
    "command": "demo_command",
    "player_id": 67079,
    "arg": "set_orientation:=reverse_landscape"
  }
}
```

---

## Example Responses

### Success response
```json
{
  "name": "ops_set_settings",
  "uuid": "93f44813-8a7d-47dc-9c21-d36f2c6fb7a8",
  "params": {
    "response_code": "SUCCESS"
  }
}
```

### Demo command success response
```json
{
  "name": "demo_command",
  "uuid": "99ed311a-4c5d-4dfb-9663-9bd73031071a",
  "params": {
    "response_code": "SUCCESS",
    "message": "Wed Aug 25 10:25:16 EDT 2021\n"
  }
}
```

### Demo command error response
```json
{
  "name": "demo_command",
  "uuid": "844c37c7-1dcb-44d3-9afb-3c710a2da2a1",
  "params": {
    "response_code": "ERROR",
    "message_json": {
      "error_msg": "sh: should_produce_an_error: not found\n",
      "error_type": "UNSPECIFIED"
    }
  }
}
```

### Download success response
```json
{
  "name": "download",
  "uuid": "1768921755848",
  "params": {
    "response_code": "DOWNLOAD_SUCCESS",
    "asset_id": "1b9b73200f307da5a59cd178423bd098-29"
  }
}
```

### Watched metrics response
Sent approximately every 2 seconds for subscribed metric values (via `update_notifications`):

```json
{
  "name": "metrics",
  "uuid": "c2f1cbea-03a7-4f2d-9d74-25f43f574152",
  "params": {
    "xmpp_stats": {
      "total_time_disconnected_ms": 1326990,
      "median_time_disconnected_ms": 1343,
      "total_disconnects": 1178,
      "last_updated": 0
    },
    "disk": {
      "disks": [{ "type": "primary", "total_bytes": 56893636608, "free_bytes": 50641846272 }],
      "last_updated": 1672791661084
    },
    "clock_drift": { "last_updated": 0 },
    "time_stats": {
      "uptime_ms": 1060840819,
      "service_uptime_ms": 1060820373,
      "last_updated": 0
    },
    "cpu": { "temperature_celsius": 52, "load": 0.27, "last_updated": 1672791661094 },
    "heap": {
      "max_bytes": 201326592,
      "current_bytes": 11005423,
      "available_bytes": 3384927,
      "last_updated": 1672791661095
    },
    "ram": { "total_bytes": 8047783936, "available_bytes": 5807235072, "last_updated": 1672791661098 },
    "network": {
      "ping_ms": 26,
      "ping_host": "msg-qa.videri.com",
      "wifi_dbm": -51,
      "last_updated": 1672791661168
    }
  },
  "type": "event"
}
```
