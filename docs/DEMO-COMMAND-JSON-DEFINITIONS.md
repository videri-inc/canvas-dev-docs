# Command JSON Definitions

Below is a list of commands that either accept or respond with messages in a JSON format.  For a more complete list of commands see the [list of Canvas Commands](DEMO-COMMANDS.md)

## Reprovision Command

The `reprovision` command provisions a Videri canvas with new connectivity and configuration settings. It accepts a JSON payload that sets the device's network, timezone, orientation, boot behavior, and the provisioning server URL it will register with.

## Usage

```
reprovision:={provisioning json}
```

Example:

```
reprovision:={"timeZone":"America/Montreal","provisioningURL":"https://api.go.videri.com/crm/v1/players/%s","networkConfig":{"ssid":"my-network","password":"my-password"}}
```

The minimum valid payload requires only `provisioningURL`:

```json
{
    "provisioningURL": "https://api.go.videri.com/crm/v1/players/%s"
}
```

## Provisioning JSON Fields

### Top-level fields

| Field | Required | Description |
|---|---|---|
| `provisioningURL` | **yes** | URL of the provisioning server. Must contain `%s` as a placeholder for the device's UUID (e.g., `https://api.go.videri.com/crm/v1/players/%s`) |
| `timeZone` | no | Olson timezone name (e.g., `America/Montreal`) |
| `name` | no | Display name for the canvas |
| `user_id` | no | Videri user ID to associate with the device |
| `orientation` | no | Screen orientation. One of: `portrait`, `landscape`, `reverse_portrait`, `reverse_landscape`, `sensor` |
| `enableLteData` | no | Enable LTE data. Defaults to `false` |
| `bootUp` | no | Boot screen configuration. Displays the Videri logo if omitted |
| `screenOnOffSchedule` | no | Scheduled display on/off times |
| `networkConfig` | no | WiFi, Ethernet, or EAP network configuration |
| `apn_setting` | no | Mobile data APN configuration (list of APN settings) |

### `bootUp`

Controls what is shown on screen during device startup.

| Field | Description |
|---|---|
| `bootUpType` | `"asset"` to show a specific asset, or `"last_displayed"` to resume the last displayed content |
| `demo_cmd` | A `show_image_id` demo command. Required if `bootUpType` is `"asset"` and `cmd` is not set |
| `cmd` | A `show_asset` command. Required if `bootUpType` is `"asset"` and `demo_cmd` is not set |

### `screenOnOffSchedule`

| Field | Description |
|---|---|
| `offFrom` | Time to turn the display off (e.g., `"3:00 AM"`) |
| `onFrom` | Time to turn the display on (e.g., `"10:00 PM"`) |

### `networkConfig`

| Field | Description |
|---|---|
| `ssid` | WiFi network name |
| `password` | WiFi password |
| `security_type` | Optional. One of: `PSK`, `WEP`, `EAP`, `Open`. Useful for hidden networks. Normally omit this field |
| `forget_others` | If `true`, forget all other saved WiFi networks |
| `disable_others` | If `true`, disable other saved WiFi networks |
| `wifiSettings` | Static IP configuration for WiFi (see below) |
| `ethernetSettings` | Static IP configuration for Ethernet (see below) |
| `eap_config` | EAP/802.1X configuration (see below) |

#### `wifiSettings` / `ethernetSettings`

| Field | Description |
|---|---|
| `useDHCP` | Use DHCP if `true`; use static IP if `false` |
| `staticIPAddress` | Static IP address |
| `networkMask` | Subnet mask |
| `routerIPAddress` | Default gateway |
| `staticDNSIP1` | Primary DNS server |
| `staticDNSIP2` | Secondary DNS server |

#### `eap_config`

| Field | Description |
|---|---|
| `eap_method` | One of: `PEAP`, `TLS`, `TTLS`, `PWD` |
| `phase2_method` | One of: `NONE`, `PAP`, `MSCHAP`, `MSCHAPV2`, `GTC` |
| `identity` | EAP identity (required for most methods) |
| `anonymous_identity` | Optional anonymous outer identity |

### `apn_setting`

Mobile data APN configuration. Fields correspond to Android APN record fields.

| Field | Description |
|---|---|
| `id` | APN record ID |
| `name` | Human-readable name for the APN (e.g., `"Onomondo"`) |
| `numeric` | MCC+MNC concatenated (e.g., `"23450"`) |
| `mcc` | Mobile Country Code (e.g., `"234"`) |
| `mnc` | Mobile Network Code (e.g., `"50"`) |
| `carrier_id` | Carrier ID; `-1` if not assigned |
| `apn` | APN string (e.g., `"onomondo"`) |
| `user` | APN username (empty string if not required) |
| `server` | APN server address (empty string if not required) |
| `password` | APN password (empty string if not required) |
| `proxy` | HTTP proxy address (empty string if not required) |
| `port` | HTTP proxy port (empty string if not required) |
| `mms_proxy` | MMS proxy address (empty string if not required) |
| `mms_port` | MMS proxy port (empty string if not required) |
| `mmsc` | MMS center URL (empty string if not required) |
| `auth_type` | Authentication type; `-1` for none |
| `type` | Comma-separated APN type string (e.g., `"default,supl,bip"`) |
| `current` | Whether this is the current APN; `1` = yes |
| `protocol` | IP protocol for data (e.g., `"IP"`, `"IPV6"`, `"IPV4V6"`) |
| `roaming_protocol` | IP protocol when roaming |
| `carrier_enabled` | Whether the APN is enabled; `1` = enabled |
| `network_type_bitmask` | Bitmask of supported network types; `0` = all |
| `subscription_id` | SIM subscription ID; `-1` for default |
| `profile_id` | Modem profile ID |
| `modem_persist` | Whether to persist to modem; `0` = no |
| `edited_status` | Edit status flag |
| `user_visible` | Whether the APN is visible in settings UI; `1` = yes |
| `user_editable` | Whether the APN can be edited by the user; `1` = yes |
| `owned_by` | Ownership flag |
| `apn_set_id` | APN set identifier |
| `set_current` | If `true`, sets this as the active APN |

## Full Example

```json
{
    "timeZone": "America/Montreal",
    "name": "name of canvas",
    "user_id": "uid",
    "orientation": "portrait",
    "provisioningURL": "https://api.go.videri.com/v1/provisioning/player/%s",
    "enableLteData": false,
    "bootUp": {
        "bootUpType": "asset",
        "demo_cmd": "show_image_id:=id|url|0|0|0",
        "cmd": null
    },
    "screenOnOffSchedule": {
        "offFrom": "3:00 AM",
        "onFrom": "10:00 PM"
    },
    "networkConfig": {
        "ssid": "ssid",
        "password": "password",
        "security_type": "PSK",
        "forget_others": true,
        "disable_others": false,
        "wifiSettings": {
            "useDHCP": false,
            "staticIPAddress": "10.1.0.10",
            "networkMask": "255.255.255.0",
            "routerIPAddress": "192.168.1.1",
            "staticDNSIP1": "8.8.8.8",
            "staticDNSIP2": "4.4.4.4"
        },
        "ethernetSettings": {
            "useDHCP": false,
            "staticIPAddress": "10.1.0.10",
            "networkMask": "255.255.255.0",
            "routerIPAddress": "192.168.1.1",
            "staticDNSIP1": "8.8.8.8",
            "staticDNSIP2": "4.4.4.4"
        },
        "eap_config": {
            "eap_method": "PEAP",
            "phase2_method": "MSCHAP",
            "identity": "user",
            "anonymous_identity": "auser"
        }
    },
    "apn_setting": {
        "id": 392,
        "name": "Onomondo",
        "numeric": "23450",
        "mcc": "234",
        "mnc": "50",
        "carrier_id": "-1",
        "apn": "onomondo",
        "user": "",
        "server": "",
        "password": "",
        "proxy": "",
        "port": "",
        "mms_proxy": "",
        "mms_port": "",
        "mmsc": "",
        "auth_type": -1,
        "type": "default,supl,bip",
        "current": 1,
        "protocol": "IP",
        "roaming_protocol": "IP",
        "carrier_enabled": 1,
        "network_type_bitmask": 0,
        "subscription_id": -1,
        "profile_id": 0,
        "modem_persist": 0,
        "edited_status": 0,
        "user_visible": 1,
        "user_editable": 1,
        "owned_by": 1,
        "apn_set_id": 0,
        "set_current": true
    }
}
```

---

## Other Commands

Other commands that return structured JSON responses or accept JSON input parameters.

### NTP

#### `get_chrony_ntp_stats_json`

Returns stats for each NTP source that chrony is tracking. Keys are indexed `src0`, `src1`, etc.

```json
{
  "src0": {
    "name": "string",
    "np": "integer",
    "nr": "integer",
    "spanned_minutes": "double",
    "freq_ppm": "double",
    "skew_ppm": "double",
    "offset_ms": "double",
    "std_dev_ms": "double"
  },
  "src1": { }
}
```

#### `ops_chrony_stats_json`

Returns the NTP stats sent to the backend monitoring/Ops console. Falls back to defaults if chrony stats are unavailable.

```json
{
  "ntp_server": "string",
  "reach": "integer",
  "rms_offset_s": "double"
}
```

---

### Network & Connectivity

#### `connection_status`

Performs a series of connectivity tests. Returns `null` for `last_provisioning_call` if the device has never provisioned. The `ssids` array contains each configured SSID and its current status. `type` within each SSID entry is omitted if the network is not visible in the current scan.

Usage: `connection_status:={timeout_ms}|{tcpHost}|{icmpHost}|{ntpHost}`

```json
{
  "last_provisioning_call": {
    "response_code": "integer",
    "auth_type": "string",
    "host": "string",
    "timestamp": "long (Unix seconds)"
  },
  "ports": { "see PortValidator result in check_network_ports" },
  "ip_address": "string",
  "ssids": [
    {
      "ssid": "string",
      "type": "string (security type, omitted if not in scan results)",
      "found": "boolean",
      "connected": "boolean",
      "auth_failure": "boolean",
      "enabled": "boolean"
    }
  ],
  "connection_status": "string (e.g. CONNECTED, DISCONNECTED)",
  "connection_error": "string or null"
}
```

#### `check_network_ports`

Tests connectivity to all ports used by the product (HTTP/80, HTTPS/443, XMPP/5222+5223, MQTT/1883+8883, ICMP, NTP/123). Hosts tested include `s3.amazonaws.com`, `v-admin.videri.com`, `msg.videri.com`, provisioned XMPP/MQTT hosts, and optionally a custom test host (default: `portquiz.net`).

Usage: `check_network_ports:={timeout_ms}|{test_host}`

**PortValidator result format** (also used by `connection_status`):

```json
{
  "dns_resolve": { "hostname": "boolean (true if DNS resolved)" },
  "HTTP": { "hostname:80": "boolean (true if TCP connect succeeded)" },
  "HTTPS": { "hostname:443": "boolean" },
  "XMPP": { "hostname:5222": "boolean", "hostname:5223": "boolean" },
  "MQTT": { "hostname:1883": "boolean", "hostname:8883": "boolean" },
  "ICMP": { "hostname": "boolean (true if ping succeeded)" },
  "NTP": { "hostname:123": "boolean" }
}
```

`ICMP` and `NTP` sections are omitted if no ICMP or NTP hosts were added.

#### `ssid_scan_json`

Returns results of the most recent WiFi scan. Useful for discovering available networks before calling `connect_ssid` or `reprovision`. `ip_address` and `link_speed` are only present for the currently connected network.

```json
{
  "networks": [
    {
      "ssid": "string (may be empty for hidden networks)",
      "security_type": "string (PSK | WEP | EAP | Open)",
      "signal_strength": "integer (dBm, e.g. -45 is stronger than -88)",
      "frequency_mhz": "integer (e.g. 2437 = 2.4GHz, 5180 = 5GHz)",
      "saved_creds": "boolean (true if device has saved credentials)",
      "enabled": "boolean (true if saved network profile is enabled)",
      "bssid": "string (MAC address of access point)",
      "connected": "boolean",
      "ip_address": "string (only present if connected)",
      "link_speed": "string (only present if connected, e.g. '400Mbps')"
    }
  ]
}
```

#### `get_connection_state`

Pass `true` as the first parameter to receive a JSON response instead of a plain string.

Usage: `get_connection_state:=true`

Note: `subtypeName` is the integer subtype code, not a string, despite the key name.

```json
{
  "state": "string (e.g. CONNECTED, OFFLINE)",
  "error": "string (e.g. NONE, WIFI_DISABLED)",
  "networks": [
    {
      "type": "integer (ConnectivityManager TYPE_* constant)",
      "typeName": "string (e.g. WIFI, MOBILE)",
      "subtypeName": "integer (network subtype code)",
      "isConnected": "boolean",
      "isAvailable": "boolean",
      "isRoaming": "boolean",
      "isFailover": "boolean"
    }
  ]
}
```

---

### Bluetooth

#### `bluetooth_list_discovered`

Returns devices found during the most recent classic Bluetooth discovery scan. `elapsed_time_bt_scan_ended_ms` is omitted if no scan has completed yet.

```json
{
  "elapsed_time_bt_scan_ended_ms": "long (ms since scan ended, omitted if scan hasn't completed)",
  "is_currently_scanning": "boolean",
  "bt_devices": [
    {
      "name": "string or null",
      "mac": "string (MAC address)",
      "bt_class": "string"
    }
  ]
}
```

#### `ble_list_devices`

Returns all BLE devices found in ongoing BLE scans. Pass `true` as the first parameter for JSON output.

Usage: `ble_list_devices:=true`

```json
{
  "bt_devices": [
    {
      "name": "string or null",
      "mac": "string (MAC address)",
      "bt_class": "string",
      "rssi": "integer (dBm)",
      "service_uuids": ["UUID strings"]
    }
  ]
}
```

#### `ble_list_canvases`

Same format as `ble_list_devices`, but filtered to only include devices advertising the Videri canvas GATT service UUID.

Usage: `ble_list_canvases:=true`

---

### Cellular & APN

#### `get_cellular_status`

Several fields are SDK-version gated and will be absent on older devices.

```json
{
  "apn": "string or null",
  "apn_name": "string or null",
  "apn_id": "integer or null",
  "sim_state": "string (UNKNOWN | ABSENT | PIN_REQUIRED | PUK_REQUIRED | NETWORK_LOCKED | READY)",
  "sim_operator": "string or null",
  "sim_operator_name": "string or null",
  "network_operator": "string or null",
  "network_operator_name": "string or null",
  "is_network_roaming": "boolean",
  "is_data_enabled": "boolean (SDK > 25 only)",
  "network_type": "string (SDK > 23 only, e.g. LTE, HSPA, EDGE)",
  "connection_state": "string (DATA_CONNECTED | DATA_CONNECTING | DATA_SUSPENDED | DATA_DISCONNECTED | UNKNOWN)",
  "registration_state": "string (SDK >= 26, IN_SERVICE | OUT_OF_SERVICE | EMERGENCY_ONLY | SEARCHING | UNKNOWN)",
  "lte_signal_strength": "integer dBm (SDK > 28, if LTE signal present)",
  "nr_signal_strength": "integer dBm (SDK > 28, if NR/5G signal present)",
  "signal_strength": "integer dBm (SDK > 28, -200 if unavailable)",
  "level": "integer 0-4 (SDK > 28)",
  "sim_serial": "string (SDK > 28)",
  "imei": "string (SDK > 28)"
}
```

#### `get_current_apn_setting`

Returns the currently active APN as an [APN Settings Object](#apn-settings-object).

#### `get_apn_settings`

Returns all APN settings usable by the current SIM card. Pass `true` to also include edited APNs that can't be used by the current SIM.

Usage: `get_apn_settings:={includeEdited}`

```json
{
  "current_apn_id": "integer or null",
  "default_mcc": "string (first 3 chars of SIM operator)",
  "default_mnc": "string (SIM operator from position 3 onwards)",
  "apn_settings": [ { "see APN Settings Object below" } ]
}
```

#### `set_apn_setting`

Updates an existing APN or adds a new one. All APN fields are optional and fall back to the current values when omitted. Include `"id"` to update an existing APN; omit it (or use `-1`) to add a new one. Returns JSON only when the input contains `"return_updated_list": true`.

Usage: `set_apn_setting:={apnJson}`

Input JSON — all fields optional except as noted:

```json
{
  "id": "integer (optional, -1 or omit to add new)",
  "name": "string",
  "mcc": "string",
  "mnc": "string",
  "numeric": "string (derived from mcc+mnc if not set)",
  "carrier_id": "string",
  "apn": "string",
  "user": "string",
  "server": "string",
  "password": "string",
  "proxy": "string",
  "port": "string",
  "mms_proxy": "string",
  "mms_port": "string",
  "mmsc": "string",
  "auth_type": "integer",
  "type": "string",
  "protocol": "string",
  "roaming_protocol": "string",
  "carrier_enabled": "integer",
  "network_type_bitmask": "integer",
  "subscription_id": "integer",
  "profile_id": "integer",
  "modem_persist": "integer",
  "edited_status": "integer",
  "user_visible": "integer",
  "user_editable": "integer",
  "owned_by": "integer",
  "apn_set_id": "integer",
  "set_current": "boolean (true to activate this APN immediately)",
  "return_updated_list": "boolean (true to return full APN list as JSON response)"
}
```

When `"return_updated_list": true`, the response uses the same format as `get_apn_settings`.

#### `reset_apn_settings`

Resets APN settings to defaults. Only returns JSON when the first parameter is `true`.

Usage: `reset_apn_settings:=true`

Response uses the same format as `get_apn_settings`.

#### `delete_apn`

Deletes an APN by ID. Only returns JSON when the second parameter is `true`.

Usage: `delete_apn:={apn_id}|true`

Response uses the same format as `get_apn_settings`.

#### APN Settings Object

Used by `get_current_apn_setting`, `get_apn_settings`, `set_apn_setting`, `reset_apn_settings`, and `delete_apn`. The `reprovision` command's [`apn_setting`](#apn_setting) field uses the same fields.

```json
{
  "id": "integer",
  "name": "string or null",
  "numeric": "string or null",
  "mcc": "string or null",
  "mnc": "string or null",
  "carrier_id": "string or null",
  "apn": "string or null",
  "user": "string or null",
  "server": "string or null",
  "password": "string or null",
  "proxy": "string or null",
  "port": "string or null",
  "mms_proxy": "string or null",
  "mms_port": "string or null",
  "mmsc": "string or null",
  "auth_type": "integer",
  "type": "string",
  "current": "integer or null",
  "protocol": "string",
  "roaming_protocol": "string",
  "carrier_enabled": "integer or null",
  "network_type_bitmask": "integer or null",
  "subscription_id": "integer or null",
  "profile_id": "integer or null",
  "modem_persist": "integer or null",
  "edited_status": "integer or null",
  "user_visible": "integer or null",
  "user_editable": "integer or null",
  "owned_by": "integer or null",
  "apn_set_id": "integer or null"
}
```

---

### Display & Hardware

#### `get_display_settings`

Returns current display calibration values.

```json
{
  "color_offsets": ["integer", "integer", "integer"],
  "color_sums": ["integer", "integer", "integer"],
  "saturation": "integer (0-100)",
  "gamma": "double",
  "brightness": "integer",
  "auto_brightness": "boolean"
}
```

#### `get_manufacturing_info`

Pass `true` as the first parameter for JSON output; otherwise returns a plain string.

Usage: `get_manufacturing_info:=true`

```json
{
  "product_sn": "string ('Cannot be read' if unavailable)",
  "dpc_serial": "string ('Cannot be read' if unavailable)",
  "part_number": "string ('Cannot be read' if unavailable)"
}
```

---

### Ethernet

#### `get_ethernet_settings`

Returns settings for a single Ethernet interface. Defaults to `eth0` if no interface name is provided.

Usage: `get_ethernet_settings:={interface_name}`

```json
{
  "mode": "string or null ('static' or 'dhcp')",
  "static_ip": "string or null",
  "subnet_mask": "string or null",
  "router_ip": "string or null",
  "dns1": "string or null",
  "dns2": "string or null"
}
```

#### `set_ethernet_settings`

Returns the updated settings for the specified interface after applying the change.

Usage: `set_ethernet_settings:={static_ip}|{subnet_mask}|{router_ip}|{dns1}|{dns2}|{interface_name}`

Response uses the same format as `get_ethernet_settings`.

#### `reset_ethernet_settings`

Resets to DHCP. With a specific interface name returns a single-key object; with no parameter resets all Ethernet interfaces and returns one entry per interface. An empty `{}` for an interface indicates the reset failed.

Usage: `reset_ethernet_settings:={interface_name}` or `reset_ethernet_settings`

```json
{
  "eth0": {
    "mode": "string or null",
    "static_ip": "string or null",
    "subnet_mask": "string or null",
    "router_ip": "string or null",
    "dns1": "string or null",
    "dns2": "string or null"
  }
}
```

#### `get_all_ethernet_settings`

Returns settings for all Ethernet interfaces on the device, keyed by interface name (e.g. `eth0`, `eth1`). Each value uses the same format as `get_ethernet_settings`.

---

### Provisioning

#### `get_provisioning_info_json`

Returns the current provisioning state of the device. `unified_host` contains the hostname only, with no protocol prefix.

```json
{
  "unified_host": "string or null (hostname only, e.g. 'api.go.videri.com')",
  "name": "string (player name)",
  "serial": "string (device UUID / serial number)",
  "player_id": "string",
  "public_key": "string (RSA public key, PEM-encoded without header/footer)"
}
```

#### `pull_provisioning`

Pulls provisioning info from a URL rather than supplying it inline. The URL should point to the provisioning stack; the device's UUID is appended automatically. Disconnects and reconnects XMPP if credentials have changed.

Usage: `pull_provisioning:={provisioning_url}`

Example: `pull_provisioning:=https://api.dev.videri.com`

#### `provision_other`

Provisions nearby canvases currently in AP mode. The provisioning JSON uses the same format as `reprovision`. If `provision_self` is `true`, the device also provisions itself after finishing. `ssid_regex` filters which AP-mode SSIDs are targeted (defaults to `^V(ideri)?AP-.*`).

Usage: `provision_other:={provisioning_json}|{provision_self}|{ssid_regex}`

#### `ble_clone_provisioning`

Provisions another canvas over Bluetooth by serial number.

Usage: `ble_clone_provisioning:={serial}|{forget_others}|{disable_others}`

Both `forget_others` and `disable_others` default to `true`.

---

### Diagnostics

#### `get_reports`

Returns cached playout reports. `maxReports` defaults to 50. Pass `true` as the second parameter to delete reports after reading.

Usage: `get_reports:={maxReports}|{deleteRead}`

```json
{
  "reports": ["array of PlayoutReport objects"]
}
```

#### `version`

Returns build and version information for the currently installed iCanvas app.

```json
{
  "build_date": "string (e.g. '12/17/25 15:55')",
  "install_date": "string (e.g. '12/17/25 15:55')",
  "version_name": "string (e.g. '6.3-andrew-2025:12:17:15:55')",
  "version_code": "integer"
}
```

#### `check_ccdse_etags`

Compares the ETag of the schedule file currently on S3 against the locally cached ETag.

```json
{
  "online": "string or null (ETag from S3)",
  "current": "string or null (currently cached ETag)"
}
```

#### `connect_ssid`

Connects to or configures a WiFi network without reprovisioning. Only `ssid` is required. `disableOthers` defaults to `false` (configure only); set to `true` to immediately connect. Omit `staticIpJson` to use DHCP. `eapJson` is only required when `securityType` is `EAP`.

Usage: `connect_ssid:={ssid}|{password}|{disableOthers}|{forgetOthers}|{staticIpJson}|{securityType}|{eapJson}|{bssid}`

**`staticIpJson`** — same format as [`wifiSettings`](#wifisettings--ethernetsettings):

```json
{
  "useDHCP": "boolean (false to use static IP)",
  "staticIPAddress": "string",
  "routerIPAddress": "string",
  "networkMask": "string",
  "staticDNSIP1": "string",
  "staticDNSIP2": "string"
}
```

**`eapJson`** — same format as [`eap_config`](#eap_config):

```json
{
  "eap_method": "string (required, e.g. PEAP, TLS, TTLS)",
  "phase2_method": "string (optional, e.g. MSCHAP, GTC)",
  "identity": "string (optional)",
  "anonymous_identity": "string (optional)"
}
```

#### `validate_challenge`

Validates a signed challenge generated by VLE. Used to verify that the canvas can authenticate against its provisioned VLE backend.

Usage: `validate_challenge:={json}`

```json
{
  "challenge": "string (required)",
  "signature": "string (required)",
  "certificate": "string (optional, PEM-encoded certificate)"
}
```

#### `get_metrics`

Accepts an optional JSON array of metric key names to filter the response. With no parameter, all metrics are returned. Valid keys are the same set posted to logstash, plus `"networks"` (from `ssid_scan_json`). Unknown keys are silently skipped.  Response provides the metrics with matching keys.

Usage: `get_metrics:=["key1","key2"]`

#### `get_settings_json`

Returns current device settings. Both filter parameters are optional JSON arrays of key names. Pass a whitelist to return only those keys; pass a blacklist (as the second param) to exclude keys. Omit both to return all settings.

Usage: `get_settings_json:={whitelistArray}|{blacklistArray}`

Example (timezone only): `get_settings_json:=["timezone"]`
Example (everything except timezone): `get_settings_json:=|["timezone"]`

```json
{
  "turn_on_time": "string (HHMM format, e.g. '0800')",
  "turn_off_time": "string (HHMM format)",
  "auto_on_off_enabled": "boolean",
  "timezone": "string (e.g. 'America/New_York')",
  "available_timezones": ["string"],
  "daily_reboot_time": "string (HHMM format)",
  "daily_reboot_enabled": "boolean",
  "display_on": "boolean",
  "current_hdmi_resolution": "string",
  "available_hdmi_resolutions": ["string"],
  "brightness": "integer (default brightness level)",
  "auto_brightness_enabled": "boolean",
  "current_brightness": "integer",
  "brightness_schedule_enabled": "boolean",
  "android_id": "string",
  "custom_logo": "boolean (true if a custom logo file exists)",
  "storage_target_free_percent": "integer",
  "storage_max_percent": "integer",
  "color_table_offsets": { "r": "integer", "g": "integer", "b": "integer" },
  "color_saturation": "integer",
  "gamma": "double (DPC300 platform only, null on others)",
  "hdmi_negotiation_mode": "string or null",
  "custom_hdmi_resolution": "string or null",
  "hdmi_delayed_start": "boolean or null",
  "default_hdmi_resolution": "string or null",
  "res_w": "integer (display width in pixels)",
  "res_h": "integer (display height in pixels)",
  "framerate": "float or null (SDK >= 23 only)",
  "default_scale_type": "string (e.g. CENTER_CROP)",
  "volume": "integer",
  "max_volume": "integer",
  "available_audio_outputs": ["string"] ,
  "current_audio_output": "string or null",
  "current_source": "string or null",
  "available_sources": ["string"],
  "source_auto_switch": "boolean or null (null if not supported by device)"
}
```