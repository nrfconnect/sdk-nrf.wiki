This page contains a log of changes that have been merged into the master branch since the last release, in reverse chronological order (latest changes first).

# `master` branch

## `nrf_desktop` application
 * Documentation is complete.
 * New HW supported: nrf52833dk_nrf52833, nrf52833dongle_nrf52833 and nrf52820dongle_nrf52820.
 * Various small improvements and bug fixes.
 * Added fail-safe erase module that, if enabled, erases settings after crash.
 * Low-latency lock added to disable slave latency until device enters power down.
 * Improved connection parameters update.
 * Shell module was removed - shell configuration is done using Zephyr config options.
 * Application boots using B0 bootloader when background DFU is enabled (B0 boots application directly from any slot).
 * MCUBoot is used only on configurations with serial recovery through USB.
 * Peripheral sends first report with delay (configurable) allowing central to be ready.
 * Config channel uses dynamic module IDs.
 * HID report data passing is reworked and unified.
 * TX power changes to improve report rate.
 * Improved usage of setting handlers.
 * Improved filtering peripherals when central does scanning.
 * Passkey support on keyboard (passkey required during device bonding).
 * System control reports are supported on keyboard.

## `aws_fota` sample
 * bugfix, trim newline characters from client ID.
 * bugfix, Sample tried to go online even if it was not offline.

## `dfu` library:
 * `dfu_target_modem` - fix failure on chunks larger than 2048 bytes.

## `lwm2m_client` sample
 * Added queue mode support.

## `nrf_802154` radio driver
 * Updated radio driver to version 2.0.0-1.pre
 * Added initial support to `nrf_802154_sl` library (version 0.1.0)
 * Added configuration module for FEM, Antenna Diversity, and WiFi Coex.

## `http_application_update` sample
 * Changed default download host and filename.

## `nrf_cloud` library
 * Exposed MQTT topics to the nRF Cloud lib.
 * Fixed a bug, a disconnect event could be sent twice to the application.

## `at_host` library
 * Use CR termination by default (revert the old behavior).

## (new) Zigbee `light_switch` sample

## (new) Zigbee `network_coordinator` and `light_bulb` samples

## (new) `zboss` Zigbee stack
 * Added support for `zboss` Zigbee stack

## (new) `ftp_client` library
 * The FTP client library can be used to download or upload FTP server files.

## `fota_download` library
 * Added support for specifying TCP port for connections.
 * Add support to set APN used. 

## `serial_lte_modem` sample
 * Added support for MQTT commands.
 * Added support for FTP commands.
 * Moved from `samples` to `applications`.

## `lte_lc` library
 * Allow to modify PSM/eDRX parameters at runtime.
 * Allow to modify PDP context and PDN authentication at runtime.

## (new) OpenThread `ot_cli` sample

## `bsdlib`
 * Updated `bsdlib` to version 0.7.1
 * Updated `bsdlib` to version 0.7.2
 * Updated `bsdlib` to version 0.7.3

## (new) OpenThread `coap_client` and `coap_server` samples

# `v1.2.99-dev1` tag

## boards renamed
 * nRF boards were renamed accordingly:

old                  |    new
:-------------------:|:-------------------|
nrf5340_dk_nrf5340   |  nrf5340pdk_nrf5340
nrf52_pca20020       |  thingy52_nrf52832
nrf52840_pca10059    |  nrf52840dongle_nrf52840
nrf52833_pca10100    |  nrf52833dk_nrf52833
nrf52810_pca10040    |  nrf52dk_nrf52810
nrf52_pca10040       |  nrf52dk_nrf52832
nrf51_pca10031       |  nrf51dongle_nrf51422
nrf52840_pca10090    |  nrf9160dk_nrf52840
nrf9160_pca10090     |  nrf9160dk_nrf9160
nrf52811_pca10056    |  nrf52840dk_nrf52811
nrf52840_pca10056    |  nrf52840dk_nrf52840
nrf51_pca10028       |  nrf51dk_nrf51422
nrf52810_pca20045    |  nrf52810dmouse_nrf52810
nrf52_pca20044       |  nrf52kbd_nrf52832
nrf52_pca20037       |  nrf52dmouse_nrf52832
nrf52840_pca20041    |  nrf52840gmouse_nrf52840
nrf52833_pca10114    |  nrf52833donglev2_nrf52833
nrf52833_pca10111    |  nrf52833dongle_nrf52833
nrf52810_pca20045    |  nrf52810dmouse_nrf52810
nrf52840_pca20035    |  thingy91_nrf52840
nrf9160_pca20035     |  thingy91_nrf9160

## k_timeout_t type become the `timeout` type
 * Kernel deprecated its integer type as timeout in (timeout, scheduling…) API, use k_timeout_t type instead.

## C/C++ Devicetree generic API used everywhere
 * C/C++ Devicetree value fetching API was reworked so it is using compatible strings and new function-like macros
   in order to match properties see: https://docs.zephyrproject.org/latest/guides/dts/api-usage.html

## `lwm2m_client` sample
 * Fixed invalid value of `APN` resource in Connectivity Monitoring object.
 * Set Cell ID information in the Connectivity Monitoring object.
 * Added delay to the reboot procedure, to allow to send a reply to the server.

## (new) `icalendar_parser` library
 * Added a library to parse iCalendar data format.

## `download_client` library
 * Fixed DNS lookup when using non-default PDN.

## `bl_storage`
 * Rename provision.h/provision_flash.h to bl_storage, and allow including it in app.
 * Add docs and tests.
 * Add monotonic version counter. The immutable bootloader will not boot an app that has a lower version than the monotonic counter.

## `spm` library
 * Make the SPM compatible with nRF53 (with or without Erratum 19).

## `gps` sample
 * GPS is now stopped while AGPS data is downloaded.
 * `getaddrinfo` will now take several attempts before reporting failure.

## (new) `nrf_cloud_agps` sample
 * A minimal sample showing how nRF Cloud and A-GPS can be used together.

## (new) `cpu_load` library
 * Added a debug module for measuring CPU load.

## `nrf9160_gps` driver:
 * GPS API was reworked.
 * nRF9160 GPS driver and samples were updated with the changes accordingly.
 * Fixed issues related to stopping GPS search.

## `aws_iot` library:
 * Add missing FOTA events handling.

## `dfu_target_mcuboot`
Store the offset of the `flash_img_ctx` struct instead of the entire struct when saving the progress.

## `at_cmd`
Moved header file to `/include/modem`

## `at_cmd_parser`
 * Moved header file to `/include/modem`
 * Fixed parsing of quoted multiline strings.

## `at_notif`
Moved header file to `/include/modem`

## `at_params`
Moved header file to `/include/modem`

## `bsdlib`
Moved header file to `/include/modem`

## `lte_lc`
 * Moved header file to `/include/modem`
 * Added the concept of events to the LTE link controller.

## `modem_info`
 * Moved header file to `/include/modem`
 * Fixed error in reading MODEM_INFO_RSRP.
 * Added APN readout.

## `modem_key_mgmt`
 * Moved header file to `/include/modem`
 * Added `modem_key_mgmt_cmp()` function to the API, which allows to compare with a credential stored in the modem.
 * Various minor fixes.

## `pdn_management`
Moved header file to `/include/modem`

## `sms`
Moved header file to `/include/modem`

## `nrf_cloud`
Moved header file to `/include/net`

## `cloud_backend.h`
Merged header into `cloud.h`

## `nrf_nor_qspi`
 * Support for single byte write/read
 * Option for writing from Flash
 * Now supports using external flash for MCUBoot

## Build system:
 * Facilitate defining non-secure boards Out Of Tree. Any board matching *_ns or *ns will now be considered non-secure, and will have the child images board set to the secure variant.
 * Added support for defining external flash in partition manager

## `nrf_cloud` library:
 * Added % FOTA download progress monitoring.
 * Added nRF Cloud A-GPS support.
 * Added support for MQTT persistent sessions.
 * Cloud connection polling moved out of the application into a separate nrf_cloud thread.

## (new) `date_time` library:
 * The library maintains the current date time UTC from multiple time sources (modem, NTP servers).

## `asset_tracker` application:
 * Ignore invalid RSRP values.
 * Added nRF Cloud A-GPS support.
 * Moved JSON handling from main to cloud_codec.
 * Fix GPS trigger on motion (Thingy91).
 * Added LED indication of blocked GPS (by LTE activity).
 * Synchronize GPS enable state with cloud shadow.
 * Added support for `lwm2m_carrier` library.

## `esb` subsystem:
 * The subsystem has been renamed to `esb` and moved from `subsys/enhanced_shockburst` to `subsys/esb`.
 * The header file and all data types have been renamed to align with the above change.

## `spm` library:
 * The secure_services sample now supports disabling some services, so it works in more bootloader configurations.
 * Disable SPM_SERVICE_PREVALIDATE since it requires the immutable bootloader.

## Immutable bootloader:
 * Expose `fw_info_ext_api_provide()` as an EXT_API, so MCUboot can use it to provide EXT_APIs from B0 to its images. This means that requesting EXT_APIs in apps works even if MCUboot is included.
 * Fix bug so it works with nRF53 SPU flash regions.

## `serial_lte_modem` sample: 
 * Added AT#XCLAC and AT#XPING commands
 * Added low power idle mode.
 * Added support for TCP/UDP server.
 * Added support for TLS/DTLS client.
 * Added AT#XSOCKETOPT and AT#XGETADDRINFO commands.
 * Added support for transmitting arbitrary hexadecimal data.
 * Added support for TCP/UDP proxy service (optional).
 * Added support for SUPL A-GPS.

## `aws_fota` library:
 * Switched from Zephyr's JSON parser to cJSON
 * Added support for MQTT persistent sessions.

## `bsdlib` library:
 * Added `NRF_EDOM` errno translation
 * Added `getaddrinfo` return value translation
 * Updated to version 0.6.2.
 * Updated to version 0.7.0.

## `at_notif` library:
 * Added protection against multiple initialization

## `at_cmd` library:
 * Added protection against multiple initialization
 * Minor bugfixes.

## `http_application_update` sample:
 * Added support for `bsdlib` initialization at system startup

## `cloud` API:
 * Improved `cloud_connect` error handling.

## `GPS` API:
 * Rework of API to make it more flexible.
 * An event handler can now be registered, and all event types from the GPS will be received, as opposed to the previous single trigger source.

# nRF Connect SDK v1.2.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/1.2.0/nrf/doc/release-notes-1.2.0.html

# nRF Connect SDK v1.1.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/1.1.0/nrf/doc/release-notes-1.1.0.html

# nRF Connect SDK v1.0.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/1.0.0/nrf/doc/release-notes-1.0.0.html

# nRF Connect SDK v0.4.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/0.4.0/nrf/doc/release-notes-0.4.0.html

# nRF Connect SDK v0.3.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/0.3.0/nrf/doc/release-notes-0.3.0.html
