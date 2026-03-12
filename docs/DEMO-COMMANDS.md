# AdSync:
- **adsync_get_rendering_service** - Usage: adsync_get_rendering_service:=package.name - returns the name of the service that is used for rendering.  Apps will have a rendering service if they are rendered though AppHost.
- **adsync_show** - Usage: adsync_show:=event_id|start_time_ms|duration_ms|uri - 1st param is the event id in the schedule, 2nd is unix time in ms for it to start, then duration in ms, followed by an optional uri of an asset which could be local or remote.  Uri can be a website (like “https://google.com“) or a local file (like file:///sdcard/video.mp4) and if it is included, the event_id is ignored.  If both the event ID and URI params are omitted 0 it will resume the schedule at the time given.
- **get_mem_info_adsync** - Returns info about AdSync's heap
- **is_adsync_paused** - Returns whether adsync is paused or not
- **pause_adsync** - This command pauses adsync
- **resume_adsync** - This command resumes adsync after pause

# Applications:
- **get_app_storage_usage** - Get storage usage info for packages. Usage: get_app_storage_usage:={package1,package2,...}. Examples: get_app_storage_usage:=com.videri.adsync,com.android.settings. If no package name specified, return all installed packages' info.

# AutoOnOff:
- **auto_on_off_disable** - disables the auto on off schedule
- **auto_on_off_enable** - enables the auto on off schedule
- **auto_on_off_get** - returns the current schedule
- **auto_on_off_set** - usage: auto_on_off_set:=on:5:15 off:20:30
- **sleep** - sleep now
- **wake_up** - wake up now

# AutoReboot:
- **disable_auto_reboot** - diables the auto reboot schedule
- **get_auto_reboot_time** - returns the time that the board is set to automatically reboot and if it is enabled or not
- **set_auto_reboot_time** - usage: set_auto_reboot_time:=hhmm - sets and enables the auto reboot schedule to the given time set as hhmm (ie. set 2115 for 9:15pm)

# Bluetooth:
- **ble_list_canvases** - lists the discovered canvases from the last BLE scan + current scan, if one is underway.  Use ble_list_canvases:=true to show this in JSON format.
- **ble_list_devices** - lists the discovered devices from the last BLE scan + current scan, if one is underway.  Use ble_list_devices:=true to show this in JSON format. Other params can be used to pass in filters as defined as [CANVAS, APPLE, ANDROID].  For example, to show only CANVAS and APPLE devices - use the command ble_list_devices:=|CANVAS|APPLE
- **bluetooth_confirm** - usage: bluetooth_confirm:=remote_device_mac - pairs with the bluetooth mac address - use bluetooth_confirm:=remote_device_mac|1 to turn off wifi during this process.
- **bluetooth_delete_paired** - usage: bluetooth_delete_paired:=remote_device_name - deletes paired device with the given name.
- **bluetooth_discover** - (previously bluetooth_audio_sync) - starts bt classic discovery - use bluetooth_discover:=1 to turn off wifi during the discovery process.
- **bluetooth_info** - returns information about the bluetooth adapter
- **bluetooth_is_discovering** - shows whether the device is currently attempting to discover new devices.
- **bluetooth_list_discovered** - lists the discovered bluetooth classic devices from the last scan + current scan, if one is underway.
- **bluetooth_list_paired** - shows the active paired device by state, address and name
- **bluetooth_reset** - deletes all paired devices
- **enable_bluetooth** - Usage: enable_bluetooth:=true/false - turns on / off the bluetooth radio.  No params will simply return the current value.
- **enable_prox_detection** - Usage: enable_prox_detection:={true/false}| - enables/disables proximity detection
- **get_ble_advert_status** - Returns the status of the BLE provisioning service.
- **get_bluetooth_mac_address** - returns the MAC address of the bluetooth
- **prox_detection_info** - Usage: prox_detection_info:={details:Boolean}|{current:Boolean} - returns information about the proximity scanner. Pass in true as 1st param to return details about the previous scan data point.  Pass in true as 2nd param to return details of devices that are currently detected.
- **set_connected_ble_command_timeout_s** - sets the amount of time in seconds after XMPP has been connected that the BLE interface starts to block commands.  No param simply returns the current value.  -1 means that there is no timeout.
- **start_ble_scan** - Usage: start_ble_scan:=10000 - starts a BLE scan manually - check ble_list_devices or ble_list_canvases for result.  1st param is the time to scan in MS

# Ccdse:
- **check_ccdse_etags** - Only valid when set to 'edge'.  Returns the etags for the online schedule, pending schedule, and the current schedule
- **check_ccdse_s3** - Returns the current online schedule.
- **delete_ad_asset** - usage: delete_ad_asset:=filename
- **get_cached_csv_reports** - Returns information on cached CSV reports
- **get_cached_report_count** - returns the count of non-uploaded reports
- **get_ccdse_polling_interval** - Returns the interval that the canvas polls the schedule at
- **get_ccdse_s3_url** - returns the URL that the device will poll if set to ccdse_s3
- **get_ccdse_status** - Returns the current state of the schedule and its settings
- **get_default_scale_type** - The default scale type AdSync will use to show assets if there is no subregion defined.
- **get_is_blocking_ads** - retrieves blocking status
- **get_last_shown_ad** - returns info about the last shown ad (start time, assets, etc.)
- **get_last_shown_ad_schedule** - returns schedule.json for the last shown ad
- **get_reports** - usage: get_reports:=<int:max_reports>|<bool:delete_after_read> - gets the cached reports with optional max_reports int value.  Set 2nd param to true to delete reports
- **get_subregion_override** - subregion being used to zoom in on part of an asset for orchestration
- **get_time_offset** - returns the current time offset in dd:hh:mm format
- **list_ccdse_logs** - lists all log files for the ccdse ads
- **override_schedule_url** - Sets the schedule url override. Usage: override_schedule_url:={url}. To reset back to the URL provided by the VLE backend, use without params - 'override_schedule_url'
- **read_ccdse_log** - usage: read_ccdse_log:=logName|charOffset - "logName" is optional, will default to the current day's log.  "charOffset" is also optional - is used to skip the first n chars in the file, or read the last n chars if the number is negative.  Example 'read_ccdse_log:=|-1000' will read the last 1000 characters from this log.
- **relaunch_last_shown_ccdse_ad** - relaunches the last shown ccdse ad
- **set_ccdse_blob_override** - Sets the schedule blob override that is used to select a blob of the given name for all assets if it is available.  Usage: set_ccdse_blob_override:={name} - example: set_ccdse_blob_override:=original to select the original blob for all assets in a schedule.  The current setting can be read via the 'get_ccdse_status' and 'get_settings' commands.  Use command without params to clear setting.  This setting is persistent.
- **set_ccdse_polling_interval** - Usage: set_ccdse_polling_interval:=interval_seconds - sets the number of seconds to wait between times the canvas checks the schedule
- **set_default_scale_type** - usage: set_default_scale_type:={scaletype} - sets the default scale type AdSync will use to show assets if there is no subregion defined.  Command with no params will reset this setting to default. Supported values are [NONE, FIT_CENTER, CENTER_CROP]
- **set_rendering_mode** - Usage: set_rendering_mode:={rendering_mode} where 'rendering_mode' is one of [DEFAULT, OPEN_GL, SURFACE_VIEW].  Sets the renderer used to display scheduled content in AdSync.  Using the command without params will return the current value.
- **set_subregion_override** - Usage: set_subregion_override:=X|Y|WIDTH|HEIGHT  - example: set_subregion_override:=0|0.5|0.5|0.5 will show the bottom left quarter of an asset.  To clear - send command without params.
- **set_time_offset** - usage: set_time_offset:=dd:hh:mm - for example, if you want to set it to be 1 day, 2 hours and 3 minutes in the future, the command is: set_time_offset:=01:02:03  -  this does not persist after reboot.
- **set_wall_override** - Usage: set_wall_override:=url_for_wall - sets all scheduled events to use the selected wall, as saved online in the same format as returned by the API at https://{{provisioning_host}}/orchestrator/v2/walls/{{wall_id}} - can see if there's an override with the 'get_settings' command
- **show_ad** - this is used to notify the device of a schedule update, triggering it to immediately check its schedule for changes
- **upload_csv_reports** - Immediately uploads cached CSV reports.  1st param is a boolean indicating whether to force it to upload the current log file.
- **upload_reports** - Usage: upload_reports:=url - Will trigger a push to the reporting server of the playout reports on this device.  url is optional and will default to posting to the pre-configured reporting server on the stack that the player is on.

# ConnectionState:
- **get_active_network_interface** - Returns the currently active network interface name, for example, 'wlan0', 'wwan0'...
- **get_connection_state** - returns current connection state.  Pass in 'true' as the 1st parameter to return response in JSON format
- **is_internet_connected** - returns true if internet is connected (local debugging)
- **offline_recovery_reboot** - Sets whether the device should reboot after 4 attempted reconnects or not
- **reconnect_xmpp** - disconnects and reconnects xmpp

# Cpu:
- **get_cpu_cores** - # of CPU cores
- **get_cpu_freq_history** - Returns CPU clock speed history per core - subsequent calls will return also return the values since the previous call.  Passing in 'true' as a parameter will include unused but supported frequency values.
- **get_cpu_temperature** - returns the current cpu temp in celsius
- **get_cpu_usage** - Returns CPU usage per core since boot - subsequent calls will return also return the usage since the previous call.
- **get_current_cpu_state** - Returns the current state of each CPU core + each thermal sensor.
- **get_temperature** - Usage: get_temperature:={source:Int}|{type:Int} - Returns the temperature as read from a source component. Source: 0=CPU, 1=GPU, 2=Battery, 3=Skin. Type: 0=Current, 1=Throttling, 2=Shutdown, 3=Throttling Below VR Min. Only supporting on SDK 24+
- **read_proc_stat** - gets the proc/stat output

# Documentation:
- **get_docs** - usage: get_docs:=filter - returns documentation for all docs, or docs that match the given filter. filter is optional
- **get_formatted_docs** - usage get_formatted_docs:=filter - returns the same as get_docs, except formatted into markdown so that it can be pasted into https://videri.atlassian.net/wiki/display/ISS/iCanvas+demo+API
- **help** - usage: help:=filter - returns documentation for all docs, or docs that match the given filter. filter is optional
- **list_commands** - returns a list of all commands supported by the the demo api
- **list_external_commands** - returns the commands that were created by other packages by registering them in their manifest
- **list_undocumented_commands** - lists all commands that are missing documentation
- **man** - Used for getting documentation for a specific demo command.

# Download:
- **cancel_all_downloads** - cancels all downloads returning a list of the downloads that were canceled.
- **cancel_id** - usage: cancel_id:=id
- **get_failed_downloads** - get a list of failed downloads
- **get_paused_downloads** - get a list of paused downloads
- **get_pending_downloads** - get a list of pending downloads
- **get_running_downloads** - get a list of currently downloading files
- **get_successful_downloads** - get a list of successfully downloaded files
- **get_unfinished_download_info** - returns all unfinished download info in a human readable way.
- **pause_all** - pause all downloads
- **pause_id** - usage: pause_id:=id
- **resume_all** - resume all downloads
- **resume_id** - usage: resume_id:=id
- **save_apk_url** - usage: save_apk_url:=url - saves apk to the apks folder
- **save_firmware_url** - usage: save_firmware_url:=url - saves firmware to the firmware folder
- **save_url** - usage: save_url:=id|url
- **set_backoff_params** - usage: set_backoff_params:=<maxFailures>|<maxBackoffMultiplier>|<rampUpIntervalMs> for example: "set_backoff_params:=5|7|5000" will set maxFailures to 5, maxBackoffMultiplier to 7, and rampUpIntervalMs to 5000 ms
- **set_storage_limit** - usage: set_storage_limit:=<targetFreeStoragePercent>|<maximumUsedStoragePercent> for example: "set_storage_limit:=30|90" will clear content until 30% of the storage is free, triggered by 90% of the storage being used.
- **turn_off_backoff** - turn off download backoff
- **turn_on_backoff** - turn on download backoff

# Lan:
- **relay_command** - Usage: relay_command:=ip_address|demo_command - this allows you to send a command to another device on the local area network and receive a response.  This is useful for troubleshooting devices that are on the network that are not connected though XMPP.  Example: "relay_command:=10.1.0.180|version"

# Logo:
- **is_showing_logo** - returns whether or not the device is currently showing the logo either though AdSync or iCanvasPlayer
- **reset_logo** - resets the logo to default
- **update_logo** - usage: update_logo:=url - sets the home screen logo to the asset at located at the given url

# Logs:
- **bugreport** - Creates a bugreport at /storage/emulated/0/icanvas/logs/bugreport.zip + uploads it.  Check status / resulting URL with the 'check_bugreport' command.
- **check_bugreport** - Returns the date that the last bugreport was taken on + last uploaded URL, the date/time on both should match if the local bugreport has been uploaded.
- **check_last_time_anr** - return the last time that the device had an ANR - to read the log use the "su_read_anr" command.
- **get_reporting_enabled** - returns the status for posting reports for anything that gets sent to the reporter service.
- **get_uploaded_logs** - Return list of uploaded log files.
- **push_logs** - Posts logs to the backend
- **set_reporting_enabled** - Usage: set_reporting_enabled:=true/false.  This enables / disables posting reports to the reporting service, including alerts, logs + playlout reports.
- **upload_bugreport** - Uploads bugreport file if it exists - use "check_bugreport" to get the updated URL.
- **upload_log_file** - Usage: upload_log_file:=file - uploads the specified file in the logs folder - will return the URL of the upload.  If this times out, you can use 'get_uploaded_logs' command to get a cached list of what was uploaded .

# Metrics:
- **get_metrics** - Returns a list of metrics.  Usage: get_metrics:=["whitelist","json","array"].  Empty params will result in the full list.  List of values returned is the same as what is posted to logstash + 'ssid_scan_json' command
- **wm_network** - Returns the current network watch list metric

# MobileNetwork:
- **delete_apn** - deletes an apn with the given ID.  Usage: delete_apn:={id}|{optional:return_updated_list(default:false)} - first param is the ID of the APN to delete + 2nd param is an optional boolean that returns the updated list of APN settings if true (default is false). Example: delete_apn:=123|true will delete the APN with ID 123 and return the updated list.
- **enable_cellular_data** - enable or disable cellular data. No parameter returns current setting.  Boolean parameter enables or disables cellular data. Example: enable_cellular_data:=false will disable cellular data.
- **get_active_network** - return current network (wifi or mobile network).
- **get_apn_settings** - return all APN settings. Use optional param to include all edited APN settings - for example: get_apn_settings:=true will return all APN settings that can be used by the current SIM card + any edited APNs that can not be used by it
- **get_cellular_service_state** - return cellular service state if available. Command only available on Android SDK >= 26
- **get_cellular_status** - return status of cellular network
- **get_current_apn_setting** - return current APN setting. Command only available on devices that support a cellular connection
- **get_data_prefer** - return data preference type.
- **get_network_class** - return current mobile network type. (2g, 3g, LTE)
- **reset_apn_settings** - resets the APN settings list to the original unedited list. Boolean parameter returns updated APN settings if true.  Example: reset_apn_settings:=true will reset list and return updated APN settings.
- **select_apn** - selects an apn.  Usage: select_apn:={id} - first param is the ID of the APN to select. Example: select_apn:=123
- **set_apn_setting** - edit or add an APN setting.  Required JSON param includes the settings that are to be changed from the original or the default in the case of adding a new setting.  Examples:<br/>	- selecting an existing setting as current: set_apn_setting:={"id":123,"set_current": true}.<br/>	- changing the APN name for an existing setting: set_apn_setting:={"id":123,"name":"My cool new APN name"}<br/>	- creating a new setting and returning the updated list: set_apn_setting:={"name":"Onomondo","mcc":"234","mnc":"50","apn":"onomondo","type":"default,supl,bip","return_updated_list":true}

# Network:
- **call** - Calls a given url. 1st param is URL, 2nd param is true to return body, false to not
- **check_network_ports** - Validates that a number of ports that are used by the product are connectable by the Canvas.  Usage: check_network_ports:=(timeout_ms)|(default_tcp_server).  If optional param 'timeout_ms' is omitted, the timeout for each socket will be set to 2000ms.  By default, all TCP ports are tested against 'portquiz.net' for comparison.  If the optional 'default_tcp_server' param is set to 'none' it will only test the servers used by Videri.  If this is set to any other value, it will be used as a default host to check all TCP ports against.
- **check_ntp_server** - Checks if the Canvas can communicate with a given NTP server.  Usage: check_ntp_server:=host|(timeoutMs) - Example: check_ntp_server:=time.nist.gov will validate that the canvas can connect to and receive a response from time.nist.gov in the default timeout.
- **check_tcp_port** - Checks if the Canvas can connect a TCP socket to a given host / port.  Usage: check_tcp_port:=host|port|(timeoutMs) - Example: check_tcp_port:=google.com|443 will validate that the canvas can connect to google.com through port 443 in the default timeout.
- **check_udp_port** - Checks if the Canvas can connect a UDP socket to a given host / port.  Usage: check_tcp_port:=host|port|(timeoutMs) - Example: check_udp_port:=8.8.8.8|53 will validate that the canvas can connect to 8.8.8.8 through port 53 in the default timeout.
- **connection_status** - Performs a series of tests on the canvas' internet connection as used by mobile clients.  Usage: connection_status:={timeout_ms}|{tcpHost}|{icmpHost}|{ntpHost} - timeout_ms: timeout to test all connections in milliseconds - defaults to 2000.  tcpHost: additional host to test all standard TCP connections against for use by HTTP, HTTPS, XMPP and MQTT.  icmpHost: additional host to ping.  ntpHost: additional NTP host to test against.
- **enable_net_stat_host_tagging** - Usage: enable_net_stat_host_tagging:=true/false.  No param will return the current set value.  This turns on/off tagging traffic by host for all network traffic that is sent/received over a TCP connection.  Results are returned by the 'get_uid_net_stats' command.
- **get_default_gateway** - Returns the current default gateway IP address - usually associated with the router's IP address on the LAN
- **get_mac_addresses** - Returns a list of all MAC addresses on the device
- **get_network_interfaces** - Returns a list of all network interfaces on the device.  Usage: get_network_interfaces:={nameFilter}|{onlyWithMac}|{onlyWithIp} - all params are optional
- **get_network_usages** - Returns the usages in a per api basis for icanvasplayer
- **get_traffic_stats** - Usage: get_traffic_stats:=true/false|start|end - returns data usage for each package installed since boot.  By default this only returns packages that have used data - to include a list of all packages, set 1st param to true. Optional 2nd param to set custom start period and optional 3rd param to set custom end period in 'yyyy-MM-dd HH:mm:ss' format.  Example: get_traffic_stats:=false|2024-03-28 00:00:00|2024-03-28 23:00:00 will return data usage from the 2 dates listed.  Note: setting the start and end times are only available on Android 7 and above (Sparks models and later).
- **get_uid_net_stats** - Usage: get_uid_net_stats:=iface|uid - where iface is the network interface (ie wlan0) and the uid is the uid of an application to filter for.
- **last_response_codes** - Returns the last response code returned from each of the VLE REST API endpoints.
- **ping_server** - usage: ping_server:=server - pings the given server.  If no server given, will ping the default server (google.com).
- **ping_videri** - performs a TCP ping to VLE

# Ntp:
- **get_chrony_ntp_stats** - Returns the stats for the pool of NTP servers that chrony is using.  More info can be found here: https://docs.fedoraproject.org/en-US/Fedora/18/html/System_Administrators_Guide/sect-Checking_if_chrony_is_synchronized.html
- **get_chrony_ntp_stats_json** - Returns the stats for the pool of NTP servers that chrony is using.  More info can be found here: https://docs.fedoraproject.org/en-US/Fedora/18/html/System_Administrators_Guide/sect-Checking_if_chrony_is_synchronized.html
- **ntp_time** - Gets the current NTP time
- **ops_chrony_stats_json** - Returns the stats that are being sent to the backend monitoring service/Ops console for chrony / ntp
- **read_chrony_config** - Reads the /data/chrony/chrony.conf file that is used for configuring the chrony NTP server/client
- **set_ntp_server** - Usage: set_ntp_server:={server} sets the NTP server.  For example: set_ntp_server:=2.android.pool.ntp.org.  No params will return the current value.
- **update_chrony_config** - Usage: update_chrony_config:=url, where the url is the url of a chrony configuration file to update to.  You can validate that this works with "read_chrony_config" or by looking for changes with "get_chrony_ntp_stats"

# Ops:
- **get_current_watch_list** - returns the current list of watched events
- **get_settings** - returns a human-readable list of persistent settings
- **get_settings_json** - Usage: get_settings_json:=["white_list"]|["black_list"] Example: get_settings_json:=["timezone"] will return just the timezone setting and get_settings_json:=|["timezone"] will return everything but the timezone. Available settings are: [turn_on_time, turn_off_time, auto_on_off_enabled, timezone, available_timezones, daily_reboot_time, daily_reboot_enabled, display_on, current_hdmi_resolution, available_hdmi_resolutions, brightness, auto_brightness_enabled, android_id, custom_logo, storage_target_free_percent, storage_max_percent, color_table_offsets, color_saturation, gamma, current_brightness, brightness_schedule_enabled, hdmi_negotiation_mode, custom_hdmi_resolution, hdmi_delayed_start, res_w, res_h, framerate, default_scale_type, volume, max_volume, available_audio_outputs, current_audio_output, current_source, available_sources, source_auto_switch, default_hdmi_resolution]
- **install_firmware_one** - usage: install_firmware_one:=url - downloads and installs the firmware at the given url in one shot
- **install_package_one** - usage: install_package_one:=url - downloads and installs the apk at the given url
- **list_installed_packages** - returns a JSON array of all installed packages, with their version names and versions codes.
- **ops_get_firmware_info** - returns firmware info formatted for the ops console
- **ops_get_media_files** - returns media file info formatted for the ops console (content tab)
- **ops_get_wifi_info** - returns wifi info formatted for the ops console
- **ops_start_app** - usage: ops_start_app:={package_name} - launches an application matching the given package name
- **ops_uninstall_package** - usage: ops_uninstall_package:=package - uninstalls given application package.

# OrthogoneService:
- **get_all_ethernet_settings** - returns all ethernet settings in JSON format.
- **get_boot_count** - Returns the boot count the bootloader uses to factory reset the firmware by.
- **get_canvas_manager_api_level** - returns the api level of the canvas manager
- **get_current_res** - Returns the current resolution
- **get_display_settings** - returns a json object of current display related settings like color offsets, saturation, gamma and brightness
- **get_ethernet_settings** - usage: get_ethernet_settings:=interface - returns settings for the Ethernet. No parameter will return the settings for "eth0".
- **get_manufacturing_info** - returns values embedded into the device at manufacturing, such as part number and serial.  Setting 1st param as 'true' will return this as a JSON
- **get_screen_res** - returns the modes supported by the connected display (ex: available resolutions = [1920x1080p60.00-0,1920x1080i60.00-2,1280x720p60.00-8])
- **reset_color_table** - resets the color table and saturation to default values. Use "reset_color_table:=true" to reset all other color-related configuration (gamma, lut, hue, contrast, color temperature, whatever applicable). This also deletes the persisted data.
- **reset_ethernet_settings** - usage: reset_ethernet_settings:=interface - sets back to dhcp and wipes static ip settings. If no parameter is provided, it will reset all ethernet interfaces.
- **reset_gamma** - resets gamma to its default value.
- **reset_lut** - reset lut. Clear all cached lut files and check S3 for any appropriate lut file to apply.
- **set_color_table_matrix** - usage: set_color_table_matrix:=a|b|c|d|e|f|g|h|i
- **set_color_table_offsets** - usage: set_color_table_offsets:=R<-1000..+1000>|G<-1000..+1000>|B<-1000..+1000> - default value is 0 - this is persisted.
- **set_color_table_sums** - usage: set_color_table_sums:=R<0..2>|G<0..2>|B<0..2> - default value is 2.  This is persisted.
- **set_ethernet_settings** - usage: set_ethernet_settings:=static_ip|subnet_mask|router_ip|dns1|dns2|interface - sets to use static ip settings as provided. The "interface" is optional and defaults to "eth0".
- **set_gamma** - set_gamma:=<0.0 .. 2.5> - this is persisted.
- **set_saturation** - usage: set_saturation:=percent - default value is 50.  This is persisted.
- **set_screen_res** - usage: set_screen_res:=mode|reboot - where mode is one of the values returned from get_screen_res . <br/>Pass the entire string as it is returned from 'get_screen_res' (ex: 1920x1080p60.00-0). This will cause the board to reboot unless 'false' is passed in as the 2nd param - for example: set_screen_res:=1920x1080p60.00-0|false.<br/>Pass an empty string "" to remove the override. The board will always use the override even if connected to another display until the empty string is passed.

# Overlay:
- **hide_overlay** - hide visual debug overlay
- **is_showing_overlay** - "returns overlay showing: True/False"
- **show_boot_overlay** - Usage: show_boot_overlay will show the boot overlay animation.  Pass in 'true' as a param to show the overlay that is used when the canvas does not have provisioning info.
- **show_overlay** - show visual debug overlay on the screen

# Package:
- **exit_running_apps** - force closes all launched apps with the exception of the iCanvas
- **get_apk_info** - usage: get_apk_info:=path - prints info about an apk at the given path
- **get_package_info** - usage: get_apk_info:=package name - prints info about an installed package
- **get_running_packages** - returns a list of running packages
- **get_running_processes** - returns a list of running processes
- **get_tasks** - returns a list of all tasks (Activities that are either cached or running in memory)
- **kill_package** - usage: kill_package:=package_name - kills process associated with package
- **kill_videri_packages** - kills all packages that start with com.videri except for com.videri.icanvasplayer and com.videri.superuserservice
- **list_command_subscriptions** - Returns a list of commands that are subscribed to by other applications.
- **list_elevated_packages** - Lists all installed packages with elevated permissions usually reserved for trusted developers.  List excludes embedded and packages signed with a known safe certificate.
- **list_packages** - Returns human readable list of packages - usage: list_packages:={options}.  1st param is a package name filter and 2nd param is a comma separated list of filters with the following values:<br/>	CORE: icanvasplayer, adsync + su_service<br/>	INSTALLED: apps that are not embedded<br/>	UPDATED: apps that were updated after 1st install (or embedded time)<br/>	EMBEDDED: apps preinstalled in the firmware<br/>	ALL: every app<br/>Example: list_packages:=videri|CORE,INSTALLED will only show the core applications + any application that was not embedded that have the string 'videri' within the package name.  Default params are 'CORE,INSTALLED,UPDATED'
- **list_packages_by_permission** - Lists all installed packages with associated permission.  Usage: list_packages_by_permission:={permission}|{include_safe_certs}|{include_embedded} - example: list_packages_by_permission:=android.permission.WRITE_EXTERNAL_STORAGE|true|true will return all packages that have the 'WRITE_EXTERNAL_STORAGE' permission regardless of how they are signed and will include embedded.  1st param is required, last 2 are optional and default to false.
- **list_running_processes** - Usage list_running_processes:=regex - no params returns all running processes.  Returns a human readable list of running processes.

# Player:
- **clear** - clears the screen to the main logo
- **delete_file** - usage: delete_file:=path - deletes a given file in the icanvas folder.  For example, to delete /sdcard/icanvas/screenshot.jpg the command is: delete_file:=sd1/screenshot.jpg  - sd2 is used for external storage icanvas dir.
- **get_boot_asset_mode** - returns the boot asset mode (asset, last_displayed, anything else will show the videri logo)
- **get_status** - returns the current XMPP status string
- **run_app** - usage: run_app:=id|package_name|activity_name|url - if activity_name is omitted, it will launch the default launcher intent
- **set_boot_asset_mode** - usage: set_boot_asset_mode:=mode - sets the boot asset mode (asset, last_displayed, anything else will show the videri logo)
- **show_image_url** - usage: show_image_url:=url ie: show_image_url:=https://upload.wikimedia.org/wikipedia/commons/5/5c/Castilleja_christii_TPrendusi_lg.jpg
- **show_web_view** - show_web_view:=url - Launch the native (webkit) browser - ie. show_web_view:=https://google.com

# Provisioning:
- **get_mode** - returns the mode that this board is in from the following: [edge, ccdse_s3, demo]
- **get_provisioning_info_json** - Returns the unified host, the name of the player, player id + the serial number, ie {"unified_host":"ops-dev.videri.com","serial":"DPC-100CA2-153810085","player_id":"47","name":"AP_L"}
- **get_xmpp_reconnect_interval** - Gets the jitter interval for XMPP reconnection
- **hide_fs** - Hides a fruit story if currently displayed.
- **identify** - Displays an identifier screen on the canvas for 10 seconds
- **info_updated** - Causes settings to sync
- **is_provisioning_sp_corrupt** - returns true if the provisioning shared preferences are a victim of sdcard corruption, false if not
- **pull_provisioning** - usage: pull_provisioning:=provisioning_url - pulls the provisioning info from the given url or from the current set url if none is given.  Will disconnect and reconnect if it's xmpp creds have changed.  Url needs to have %s given in place of the device's uuid - ie: pull_provisioning:=https://api.dev.videri.com should put the player on the dev stack, if it already exists on that stack.
- **push_public_key** - pushes public key to the VLE backend. Usage: push_public_key:={url} - url is optional to send to a host the canvas is not currently on.
- **reprovision** - reprovision:={provisioning json} - provisions the board with the provisioning JSON that is used to set the device's connectivity information
- **set_mode** - sets the mode that this board should be in. usage: set_mode:=mode where mode is one of: [edge, ccdse_s3, demo]
- **set_xmpp_reconnect_interval** - Sets the jitter interval for XMPP reconnection in seconds. Usage: set_xmpp_reconnect_interval:=<minInterval>|<maxInterval>|
- **show_fs** - show_fs:={#} - shows fruit story corresponding to #1-8. <br/> 1. fighting <br/> 2. lonely <br/> 3. love <br/> 4. meeting <br/> 5. party <br/> 6. singer <br/> 7. team <br/> 8. wedding<br/>show_fs:={#}|{int} - Add optional custom millisecond value (defaults 60000ms).
- **sync_settings** - Causes settings to sync and returns if successful or failed.
- **validate_challenge** - Validates the signed challenge generated by VLE. Usage: validate_challenge:={"challenge":"challenge_str","signature","signature_str","certificate":"signed certificate pem"}

# Ram:
- **get_mem_info** - returns info on RAM + heap
- **meminfo** - meminfo:={processes:int}|{filter:string}|{show_summary:bool} - shows ram usage per process.  All params are optional - use {processes} to limit the output of the number of processes returned to the top n processes by ram usage, {filter} will filter the processes by name and {show_summary} will show a summary of ram usage by type.  Example: meminfo:=5|videri|true will show the top 5 processes with 'videri' in the name and will show the summary.

# Remote:
- **ble_clone_provisioning** - provision another canvas over BLE. Usage: ble_clone_provisioning:={serial}|Bool:forget_others|Bool:disable_others - the default for 'forget_others' and 'disable_others' are both true.
- **ble_cmd** - Sends a demo command to a canvas with the given serial over BLE. Usage: ble_cmd:={serial}|command - finding canvases use the command 'ble_cmd_canvases'
- **ble_cmd_canvases** - Lists scanned canvases for use with 'ble_cmd'.  Usage: ble_cmd_canvases:={serial_filter}|{min_last_seen_s}|{min_dbm} - serial_filter: filter to only include canvases that contain the given substring. min_last_seen_s: filter only the canvases that have been seen within this number of seconds. min_dbm: filter canvases with a signal strength greater than this dbm
- **get_provision_other_result** - returns a list of success / failure by ssid from the last time provision_other was called.
- **provision_other** - provision nearby units currently in AP mode. Usage: provision_other:=String:provisioning_json|Bool:provision_self|String:ssid_regex - provisioning_json is the same json that is used in the 'reprovision' command.  If provsion_self is set to true, the device will provision itself with the same json after it finished provisioning all others - defaults to false.  If ssid_regex is used, it will provision all ssids that match the regex given - defaults to ^V(ideri)?AP-.*
- **provision_other_list** - provision nearby units currently in AP mode. Usage: provision_other:=String:provisioning_json|Bool:provision_self|String:ssid1|String:ssid2|String:ssid3... - provisioning_json is the same json that is used in the 'reprovision' command.  If provsion_self is set to true, the device will provision itself with the same json after it finished provisioning all others - defaults to false.  All params past this are treated as a list of SSIDs.
- **set_ble_cmd_mtu** - set MTU value used by ble command. Usage: set_ble_cmd_mtu:={mtu}, mtu range: 23 ~ 515. When mtu is omitted, return the current MTU value.

# Screen:
- **cec_cmd** - Usage: cec_cmd:={command} - sends a command to a connected device over HDMI.  Example commands: otp, mute, volume-up, volume-down, power-off-function, power-on-function.  No params will return the full list of supported commands.
- **cec_hdmi_enable** - Usage: cec_hdmi_enable:={true/false}.  True will automatically turn on / off TV + change input to this device if HDMI is connected and it supports HDMI-CEC
- **check_screenrecord** - usage: check_screenrecord - show the current status of screen recording and uploading.
- **enable_brightness_schedule** - Usage: enable_brightness_schedule:=true/false - enables or disables the brightness schedule. No param will return the current setting.
- **get_accelerometer_offset** - returns the software offset of the accelerometer orientation. If not 0, icanvasplayer will override the OS's orientation logic (using software_sensor).
- **get_backlight_intensity** - Returns the PWM value of the backlight. Will return -1 if it cannot be read
- **get_brightness** - returns the current brightness setting/brightness mode. Note: you should use "get_backlight_intensity" if you want to know what the actual current backlight level is.
- **get_brightness_schedule** - returns the current brightness schedule
- **get_brightness_schedule_times** - returns the start times for the brightness schedule for the current day
- **get_default_screen_overscan** - returns the calculated default overscan settings based off of the values returned in 'get_default_screen_visible_area'
- **get_default_screen_visible_area** - returns the visible screen area as set in the manufacturing.ini file (if set)
- **get_dpi** - returns the dpi setting of the firmware
- **get_hdmi_settings** - Return the current HDMI settings.
- **get_orientation** - returns the current orientation of the screen.
- **get_res** - returns the current resolution of the screen.
- **get_screenshot** - Usage: get_screenshot:=true to upload screenshot.  get_screenshot:=false to see result.  No params will default to false
- **hdmi_auto_switch** - Enables / disables HDMI auto switch behaviour.  Usage: hdmi_auto_switch:=true/false.  No param will return the current value.
- **is_blackscreen** - returns whether the display screen is black or not
- **lut_info** - returns all the cached lut files info.
- **reset_hdmi_settings** - Reset HDMI settings. Usage: reset_hdmi_settings:={reboot:bool}. The default for reboot is false.
- **screenrecord** - usage: screenrecord:=time|size|quality, where time is [1~180], size is "fhd/qhd", quality is "high/low". The default is 180seconds@fhd@high. ie: 1) screenrecord:=30|qhd|low - Record screen for 30 seconds in qHD(960x540) with 2Mbps bitrate. 2) screenrecord - Record screen for 180s@1920x1080@4Mbps
- **set_auto_brightness** - usage: set_auto_brightness:=0/1 sets the brightness to auto or manual
- **set_brightness** - usage: set_brightness:=<0 .. 255> - only works on iCanvas. Sets the brightness mode to manual and to a level of 0- 255
- **set_color_matrix** - Sets the color matrix with a param that is a 1 dimensional 4x4 matrix (16 values) - to set back to default call without params
- **set_color_temperature** - Usage: set_color_temperature:=temperature - Sets the color temperature to the given value. On Allsee devices: temperature is 1(Warm) or 2(Standard), no parameter returns the current temperature.
- **set_contrast** - usage: set_contrast:=percent - The value range is [1, 100], the default is 50. This is persisted. On Allsee devices, no parameter returns the current contrast.
- **set_delayed_hdmi_start** - Set if to do a HDMI re-enable after booting. Usage: set_delayed_hdmi_start:={re-enable:bool}|{reboot:bool}. The default for both parameters are false.
- **set_hdmi_color_space** - Set HDMI color format. Usage: set_hdmi_color_space:={color}|{reboot:bool}. The color must be either "RGB888" or "UYYVYY8". The default for reboot is false.
- **set_hdmi_res_mode** - Set hdmi resolution mode and reboot. Usage: set_hdmi_res_mode:={mode}|{custom_res}. mode is one of <edid,predefined,custom>. "edid": resolutions from EDID. "predefined": resolutions from predefined list. "custom": resolution specified by the 2nd parameter "custom_res"
- **set_lut** - Usage: set_lut:=url - Sets the lut to a given lut file.
- **set_orientation** - this sets the activity's orientation. Required param: orientation [software_sensor, reverse_landscape, reverse_portrait, sensor, portrait, landscape].<br/>example: set_orientation:=landscape
- **set_pixel_density** - Usage: set_pixel_density:={density/reset}.  Will set the desired pixel density of the screen. Example: set_pixel_density:=160 to set to 160 dpi, set_pixel_density:=reset to reset to default. No params will return the current value.
- **set_source** - Sets the video source input to use. Usage: set_source:={source} where source is a value is one of [ANDROID] - no params will return info about the current source
- **upload_screenrecord** - usage: upload_screenrecord - upload the last screen record to S3.

# SuperUser:
- **adb_enable** - usage: adb_enable:={enable:Boolean} where 'enable' will turn on / off ADB.  Example 'adb_enable:=true' will turn on ADB support.  Note that the developer's adb key will need to be accepted - see 'add_adb_key' command.  No params will return the current setting.
- **add_adb_key** - usage: add_adb_key:={public_key} - adds adb public key to device, authorizing it to use ADB debugging.
- **android_factory_reset** - requests an android 'factory reset', which resets the current version of the firmware to its initial state (resets settings, apk versions etc.).
- **delete_adb_keys** - usage: deletes the list of authorized public ADB keys.
- **force_suspend** - requests that the device enters a 'suspended' state.  Use with care as there is no way to remotely exit this state.  Requires Android 10 or later.
- **get_firmware_info** - usage: returns a list of firmware properties.
- **is_logcat_to_file** - whether or not logcat is logging to /sdcard/icanvas/logs/logcat.txt
- **read_adb_keys** - usage: prints out a list of all authorized public ADB keys.
- **set_logcat_to_file** - usage: set_logcat_to_file:=true/false - sets whether to redirect logcat to /sdcard/icanvas/logs/logcat.txt or not.  Note: this setting is persistent
- **su_adb_wifi** - usage: su_adb_wifi:=5555 - 5555 being the port that adb will listen on.  To turn off adb wifi issue su_adb_wifi:=-1  -  note you need to run "adb connect {ip address of board}" on your laptop in order to connect.  Wifi will persist on port 5555 as of SuperUserService build #4 after reboot.
- **su_apk_install** - usage: su_apk_install:=apk_file_name
- **su_apk_uninstall** - usage: su_apk_uninstall:=str:package_name|bool:keep_data - example: 'su_apk_uninstall:=com.videri.adsync|true' will delete the adsync app, but keep any private data that it has saved.
- **su_firmware_install** - usage: su_firmware_install:=file_name|force - file_name = file name of the update zip to install, force = true if you want to skip the signature check, false if you don't
- **su_firmware_install_path** - usage: su_firmware_install_path:=path|force - path = full path to install firmware, force = true if you want to skip the signature check, false if you don't
- **su_init_settings** - initialises a number of system preferences
- **su_list_anrs** - Usage: su_list_anrs:=bool:parse_cause - this returns the current list of anr files, with an optional param to parse the cause.
- **su_list_files** - usage: su_list_files:=dir - lists all files in the given dir
- **su_list_pstore** - Usage: su_list_pstore - this returns the list of files in /sys/fs/pstore/.
- **su_list_tombstones** - Usage: su_list_tombstones:=bool:parse_cause - this returns the current list of tombstone files, with an optional param to parse the cause.
- **su_logcat** - usage: su_logcat:=(logcat params)|(filter) - this is the same thing as logcat, except that it runs on the superuser service, so we end up with logs for more processes than just the icanvas apk. example: su_logcat:=-v long|videri.  Note: 1st param is only supported on SDK 24+
- **su_power_cycle** - powers off device, waits 20 seconds, and powers it back on
- **su_read_anr** - Usage: su_read_anr:=[file name(from the result of su_list_anrs)]. Reads the content of anr file in /data/anr/. If no file name specified, the most recent anr file's content will be return
- **su_read_pstore** - usage: su_read_pstore:=name - read contents of pstore file by name
- **su_read_tombstone** - usage: su_read_tombstone:=name - read contents of tombstone file by name
- **su_reboot** - reboots the device
- **su_top** - usage: su_top:=num_processes - returns result of top command - default num_processes is 5
- **su_version** - complete version info for su

# Triage:
- **check_triage** - will immediately query the triage service - check logcat for the response - setting 1st param to true bypasses the maintenance window to force an immediate update.  False will restore to normal.  Note - this will be reset to false once all updates have completed.
- **disable_triage** - disables triage updates
- **enable_triage** - enables triage updates
- **triage_status** - Returns the status of the triage service

# UsbDevice:
- **enable_usb** - Usage: enable_usb:={enable:Boolean}|{number:Int} - enables or disables the USB ports on the device. 2nd param to specify the USB port number. No the second param means for all ports. No the first params returns the current value. Only available on TCL and Allsee devices

# Utils:
- **back_key** - Injects back key
- **clear_cache** - Deletes all cached media files in shared/external storage directory. Also deletes all Videri packages' cache, or a Videri package's cache if provided as parameter.<br/>example: clear_cache:=com.videri.adsync
- **del_key** - Injects del key
- **delete_asset_id** - usage: delete_asset_id:=type|id - deletes all versions of an asset
- **delete_save_data** - deletes saved data from the shared prefs
- **demo_system_details** - returns details about the system
- **disable_logs** - disables logging to logcat
- **dmesg** - reads the contents of /storage/ramdisk/dmesg.txt
- **echo** - returns the same text as you send as a param.
- **enable_ir_remote** - Usage: enable_ir_remote:={enable:Boolean}|{reboot:Boolean} - enables / disables the infrared remote control. No params will return the current value. 1st param sets the enabled state. Optional 2nd param sets whether to reboot after changing the state (default is false).
- **enable_ir_remote_home_key** - Usage: enable_ir_remote_home_key:={enable:Boolean} - enables / disables the home button on the infrared remote control. No params will return the current value.
- **enable_logs** - enables logging to logcat
- **enable_touch_screen** - Usage: enable_touch_screen:={enable:Boolean} - enables / disables the touch screen. No params will return the current state.
- **enter_key** - Injects enter key
- **enter_text** - Enters given text.  Required param: text to enter.
- **ethernet_mac_address** - returns the ethernet mac address
- **free_up_space** - usage: free_up_space:=target_free_space_in_bytes - deletes media files until the requested free space is achieved. The call will give priority to deleting assets based on how long it has been since they were last accessed.
- **get_available_timezones** - reads the Olson times that are available to be set by the board
- **get_downloaded_apks** - gets the list of files in the apks directory
- **get_downloaded_firmwares** - gets the list of files in the firmware directory
- **get_files** - returns a json object of all files on the media folder of the main SD. Use get_files:=1 for external SD.
- **get_hardware_rotation** - returns the value of ro.sf.hwrotation that is set when you want to rotate the entire OS
- **get_hdmi_state** - Returns info on whether the hdmi is connected.
- **get_hwinfo** - returns the value of ro.boot.hwinfo
- **get_md5** - usage: get_md5:=/sdcard/icanvas/file.txt - returns the md5 of a given file
- **get_media_files** - returns a list of the downloaded images, videos and vpl files with last accessed time (only primary SD)
- **get_part_info** - returns the parsed partnumber as a json object
- **get_part_number** - returns the part number of the device
- **get_time** - returns Current time/date in human readable format
- **get_timezone** - returns the current timezone of the device
- **get_volume** - returns audio volume info
- **keyevent** - Injects any key. Usage: keyevent:={key code}. Example: keyevent:=4 to inject "back" key. For possible key codes, see: https://www.temblast.com/ref/akeyscode.htm
- **list_sensors** - Returns available sensor objects
- **logcat** - returns the standard android log - a very useful example for debugging wifi is: logcat:=-v long -b radio if you want to filter the output you just need to add a filter as a 2nd param ie. "logcat:=-v long|Exception" will output the equivalent of "logcat -v long | grep Exception" on the command line.  Note: 1st param is only available on SDK 24+
- **native_info** - Returns info about the native environment
- **read_settings** - return list of system settings like wifi optimisations, lockscreen enabled, adb enabled, ntp server, ntp timeout, install non market apps, screen off timeout, wifi sleep policy, stay awake, etc.
- **reset** - deletes the save data, forgets all wifi aps and reboots
- **sensor_data** - Returns sensor data
- **serial** - returns the serial #
- **set_allsee_speaker_volume** - usage: set_allsee_speaker_volume:={volume:Int}|{mute:Boolean}. Volume range: 0 ~ 100. No params will return the current value. Only supported for Allsee devices.
- **set_audio_output** - Usage: set_audio_output:={device:String} - sets the current audio output device. Use the command without params to return the list of available devices and which one is currently being used.
- **set_status** - Updates the status with given text.  Required param: text.
- **set_timezone** - sets the current timezone. Required param: Olson timezone.<br/>example: set_timezone:=America/Montreal
- **set_volume** - usage: set_volume:=7|15 - 1st parameter is for the master volume, 2nd for the music volume. Both params are optional (set_volume:=7 for only setting the master volume, set_volume:=|15 for only setting the music volume) - The master volume is based on a scale of 0-7 and the music volume is 0-15 for the DPC-3xx units.  For newer units, only the music volume is supported.
- **tab_key** - Injects tab key
- **total_memory** - total space on main SD
- **total_storage** - total space on secondary SD
- **used_storage** - used space on secondary SD
- **uuid** - The device id (serial number)
- **version** - returns the build / install dates
- **wifi_ip** - returns the ip address of the wifi

# Wifi:
- **connect_ssid** - usage: connect_ssid:=string:ssid|string:password|bool:disableOthers|bool:forgetOthers|string:staticConfigJson|string:securityType|string:eapConfigJson|bssid - connect/configure the given ssid (ssid is the only value that is reqiured).  If disableOthers is true, will immediately try to connect to that ssid (defaults to false, which just configures it).  If forgetOthers is set to true it will only ever connect to the given ssid. staticConfigJson passes the same JSON object that is used for static ip address assignment.  Omitting this json set to DHCP.  Security type if defined must be one of: [WEP, EAP, PSK, Open]<br/>example: connect_ssid:=Videri|greenbanana284|true|true|{"useDHCP":"false","staticIPAddress":"10.1.0.160","networkMask":"255.255.255.0","routerIPAddress":"10.0.2.1","staticDNSIP1":"8.8.8.8","staticDNSIP2":"4.4.4.4"}|EAP|{"eap_method":"PEAP","phase2_method":"MSCHAP","identity":"user","anonymous_identity":"auser"}|ba:fb:e4:92:4b:9c
- **connect_to_strongest_wifi** - will connect to the wifi with the strongest signal strength.  Passing in a param of 'true' will attempt to connect to any available open network if no configured network is available.
- **current_bssid** - returns detailed information on the current connected BSSID
- **current_ssid** - returns the current ssid that the device is connected to
- **disable_all_wifi_networks** - Disables all saved wifi networks
- **disable_ssid** - usage: disable_ssid:=ssid - disables a given ssid (disconnects if connected)
- **enable_all_ssid** - This will enable all currently disabled ssids
- **enable_ssid** - usage: enable_ssid:=ssid - enables a given ssid
- **forget_all_wifi_networks** - forgets all registered ssids
- **forget_ssid** - usage: forget_ssid:=ssid - forgets the given ssid (disconnects if connected)
- **get_advanced_wifi_stats** - Returns advanced wifi stats
- **get_configured_ssid_info** - returns all readable info about all wifi networks that have been configured (useful to check static ip settings)
- **get_ipAssignment** - Returns wifi static ip assignment for the current network
- **get_last_connected_ssid** - returns last connected ssid if it was connected to any since the last time the service was started
- **is_in_server_mode** - returns if the device is in server mode
- **link_speed** - returns the current link speed of the wifi connection
- **list_configured_ssid** - returns a full list of all enabled + disabled wifi ssids that have been configured
- **list_enabled_ssid** - subset of list_configured_ssid, only returning the list of enabled ssids (the ones that the OS will try to connect to).
- **list_open_ssid** - lists only the ssids that have no security
- **list_ssid** - scans and lists the ssids that are currently visible.  Optional regex parameter for filtering available - example:  'list_ssid:=^V(ideri)?AP-.*' to see all videri ap
- **mac_address** - returns the wifi mac address
- **set_ap_mode** - usage: set_ap_mode:=1 - puts the device into AP mode and starts the web server (set_ap_mode:=0 disables it - can be accessed only from cellular).
- **ssid_scan** - perform a scan for ssids
- **ssid_scan_json** - Return a json of the last ssid scan
- **start_server** - starts the web server
- **stop_server** - stops the web server
- **wifi_disable** - disables the wifi radio
- **wifi_enable** - enables the wifi radio
- **wifi_reconnect** - disconnects wifi for 2 seconds and then reconnects to it. Optional parameter to set the delay time in milliseconds to reconnect.
- **wifi_strength** - returns the strength of the current connection