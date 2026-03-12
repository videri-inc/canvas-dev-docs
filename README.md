# Videri Canvas Documentation

## About the Videri Platform

Videri is a digital signage platform that combines purpose-built hardware with cloud-based software for managing and deploying content across commercial displays. Marketed as "easy, flexible, and interoperable," Videri targets retail and commercial environments with a focus on slim, low-power hardware that requires no external media players.

### Hardware

Videri's digital canvases are self-contained Android-based displays — ultra-slim, flush-mount panels with thin bezels that require only a single power cable. The platform also offers **SparkBridge**, a media player that brings Videri software management to existing third-party displays.

Supported Videri hardware models:

| Model | Resolution | Device Pixel Ratio |
|---|---|---|
| Spark5 | 2160×3840 (UHD portrait) | 3 |
| Spark4 | 2160×3840 (UHD portrait) | 3 |
| Spark3 | 1080×1920 (HD portrait) | 1.5 |
| Spark2 | 1080×1920 (HD portrait) | 1.5 |
| SparkQ+ | 1920×1920 (square) | 1.5 |
| Spark Bridge+ | various (HDMI output) | 1.5 |

### Software Platform

Videri devices run **Android 6.0+** with a custom OS build. Content is managed through the Videri CMS at [go.videri.com](https://go.videri.com). Supported content types include Android apps, images, videos, and websites (via WebView backed by Chromium 101+).

Key platform capabilities:
- **Content management** — remote provisioning, scheduling, permission-based access, and dynamic content rules
- **Monitoring** — real-time network health, proof-of-play reporting, CPU/energy metrics
- **Orchestration** — coordinate content across single displays or multi-canvas "Wall" layouts

## Command JSON Format

Commands are sent as JSON objects using the API described in [docs/COMMAND-API.md](docs/COMMAND-API.md). Each command has a `name`, a `uuid` for response matching, and a `params` object with command-specific arguments.

One key command is `demo_command`, which is a pass-through that wraps any canvas command string in its `params.arg` field. This gives access to the full set of device commands:

- **[docs/DEMO-COMMANDS.md](docs/DEMO-COMMANDS.md)** — complete list of canvas command strings (e.g. `set_brightness:=200`)
- **[docs/DEMO-COMMAND-JSON-DEFINITIONS.md](docs/DEMO-COMMAND-JSON-DEFINITIONS.md)** — JSON schemas for commands that accept or return structured JSON payloads

### API Commands

The following commands are defined directly in the Command API (see [docs/COMMAND-API.md](docs/COMMAND-API.md)):

| Command | Description |
|---|---|
| `demo_command` | Pass-through to any canvas command string |
| `ops_start_app` | Launch an installed Android app by package name |
| `ops_get_settings` | Query canvas settings |
| `ops_set_settings` | Apply canvas settings |
| `ops_get_media_files` | List cached media files |
| `ops_get_installed_packages` | List installed Android packages |
| `ops_install_package` | Install an APK from a URL |
| `ops_uninstall_package` | Uninstall an Android package |
| `ops_get_firmware_info` | Query firmware version and hardware info |
| `ops_install_firmware` | Install a firmware archive from a local path |
| `ops_download_firmware` | Download (and optionally install) firmware from a URL |
| `ops_connect_to_network` | Connect to a WiFi network |
| `update_notifications` | Subscribe to real-time metric/event streams |
| `info_updated` | Notify the canvas that its player model has been updated |
| `save_asset` | Download a demo asset |
| `show_asset` | Display a demo asset |
| `clear_display` | Clear the display (show Videri logo) |
| `show_ad` | Trigger an immediate schedule check (edge mode) |
| `delete_assets` | Delete demo assets by ID |

### Demo Commands

Demo commands are low-level instructions sent directly to a device to control its hardware, software, and content playback. Commands are organized into the following categories:

| Category | Description |
|---|---|
| **AdSync** | Control the ad/content scheduler — pause, resume, show specific events or URIs |
| **Applications** | Query app storage usage for installed packages |
| **AutoOnOff** | Configure and manage the display's power-on/power-off schedule |
| **AutoReboot** | Schedule or disable automatic device reboots |
| **Bluetooth** | Bluetooth connectivity management |
| **ConnectionState** | Query current network connection state |
| **CPU** | Query CPU usage and performance metrics |
| **Download** | Manage asset downloads to the device |
| **LAN / Network / WiFi / MobileNetwork** | Configure and query wired, wireless, and cellular network settings |
| **Logs** | Retrieve device logs for diagnostics |
| **Metrics** | Query runtime performance metrics |
| **NTP** | Configure network time synchronization |
| **Ops** | Device operations — firmware updates, package install/uninstall, app start/stop, settings |
| **Overlay** | Manage on-screen overlay content |
| **Package** | Query and manage installed Android packages |
| **Player** | Control the content player |
| **Provisioning** | Device provisioning and registration |
| **RAM** | Query memory usage |
| **Remote** | Remote control commands |
| **Screen** | Screen/display control (brightness, orientation, etc.) |
| **Triage** | Diagnostic and troubleshooting commands |
| **Utils** | General device utilities |

### Sending Commands via the REST API

Commands can be sent to devices programmatically using two endpoints documented at [Videri Developer Portal](https://developer.videri.com):

- **`POST /messaging/sync_command`** — Sends a command to a **single device** and waits for a response. Returns a `CommandResponse` with a `response_code` of `SUCCESS`, `FAILED`, `TIME_OUT`, `INVALID_COMMAND`, or `DEVICE_OFFLINE`.

- **`POST /messaging/batch_command`** — Sends a command to **multiple devices** asynchronously (fire-and-forget). Targets are specified as an array of `PlayerTarget` objects. Returns 200 once commands are queued; no per-device response is returned.

Both endpoints accept a payload as described in command names in [COMMAND-API.md](docs/COMMAND-API.md)).

### Developing for Videri

Apps are standard Android APKs deployed via the Videri CMS. The platform auto-grants all runtime permissions at install time (no in-app dialogs). Apps must be signed with a production certificate, and every update must increment `versionCode`.

See the [videri-inc/videri-app-examples](https://github.com/videri-inc/videri-app-examples) repository for example apps covering:
- Reading per-schedule key/value variables via launch intents (`appvar-example`)
- Communicating with the iCanvasPlayer via the `VServiceConnection` AIDL interface (`icanvas-interface-example`)

The platform also supports scheduling websites (via WebView backed by Chromium 101+). See [videri-inc/webapp-docs](https://github.com/videri-inc/webapp-docs) for details on developing and deploying web content for Videri displays.
