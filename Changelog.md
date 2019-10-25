This page contains a log of changes that have been merged into the master branch since the last release, in reverse chronological order (latest changes first).

# `master` branch

## MQTT
nRF Connect SDK copy of the MQTT library was dropped. The upstream MQTT library is used all across the NCS now.

## (new) DFU Context Handler
- Introduced a new subsystem called the DFU context handler. Its purpose is to abstract the specific implementation of how a DFU procedure is implemented.

## Flash protection driver (fprotect)
- Uses Hardware (BPROT, ACL, or SPU) to protect flash areas from being changed.
- Used by the immutable bootloader.

## bootloader library (immutable bootloader)
- Created a `bl_validate_firmware()` function, available to be called from subsequent boot steps, which can be used to ensure that a received upgrade will be accepted by the immutable bootloader.
- Refactored bl_crypto_client into bl_client.

## fw_metadata library
- fw_metadata was renamed to fw_info.
- Most functions, macros etc. have changed name as a result.
- Added documentation.

## flash_patch driver
- Add flash_patch "driver". When included, the driver writes to UICR to disable flash patch functionality during the first boot of the image.

## fw_metadata library
- Allow the firmware info struct to be placed at one of three offsets (0x200, 0x400, 0x800). Search all these offsets when looking for firmware info. Change default to 0x200.

## bootloader library (immutable bootloader)
- Refactor boot validation code.
- Move provision page next to code (instead of end of flash)
- Remove custom startup and debug code.

## spm library
- added new non-secure-callable function `spm_firmware_info`

## nrf_cloud library
- adopt to the new device shadow format

## at_host
- now uses a dedicated workqueue instead of the system workqueue
- miscellaneous fixes and improvements

## at_cmd_parser library
- The library has undergone serious refactoring.
- AT notification dispatcher was added.

## added thing91/usb_uart_bridge
- added the usb_uart_bridge for thingy91 to bridge USB and UART comms.

## aws_fota library
- implemented fetching of AWS jobs. This allows for a device to be updated without having to be online at the time the update is created.
- refactored aws_fota and aws_jobs code (improved function names, extract common functionality, re-use topic buffers given to aws_jobs)
- added aws_jobs unit tests

## liblwm2m_carrier
- added LwM2M carrier library with Verizon Wireless network support
- Added lwm2m_carrier sample

## lte_link_control changes:
- added PLMN lock option, default false
- added PDN connection authentication option, default false
- new modem modes without GPS (LTE-M or NB-IoT only)
- added network fallback mode
- other minor improvements/fixes
- added function to get the periodic TAU and active time settings from the current network registration status
- added function to get current functional mode
- added function to get current network registration status (not registered, roaming, registered home network)
- added function to get and set system mode (LTE-M, NB-IoT and GPS)

## (new) nRF9160 GPS driver
- Update asset_tracker to use the new driver.

## (new) lwm2m_client sample

## (new) NFC Type 2 Tag parser
- Added the NFC Type 2 Tag parser.
- Extended the `tag_reader` sample with parsing and printing of the Type 2 Tag content, including NDEF messages.

## (new) NDEF message and record parser

## dk_buttons_and_leds
- Added support for boards with LED/Button pins on different GPIO Ports.

## download_client
- Added support to specify an access point name for the packet data network.
- Header moved under `/net` from root include folder.
- A `DOWNLOAD_CLIENT_EVT_ERROR` is now reported when unable to parse the HTTP header, with error reason `EBADMSG`.
- Returning 0 when receiving `DOWNLOAD_CLIENT_EVT_ERROR` will now let the library retry the download.

## bsdlib
- bsdlib_init() now returns the value of bsd_init(), instead of (only) zero.
- Untranslated errnos set by bsdlib are now overriden with a magic word (0xBAADBAAD), instead of EINVAL, and a log message is printed. If ASSERTs are enabled, the application will assert.
- DFU socket is now available through the socket offloading mechanism.
- PDN socket option translation for in the socket offloading.
- Added offloading of local sockets.
- Samples that use bsdlib now make use of `CONFIG_NET_NATIVE=n` option to save RAM/ROM.

## (new) PAW3212 driver 

## (new) nrf52810_pca20045 board

## (new) nrf52_pca20044 board

## AT Command driver
* Added option to initialize the driver manually.

## nrf9160_pca20035 board
* Removed support for earlier hardware versions of nrf52840_pca20035 and nrf9160_pca20035. From now on, only the latest hardware version is supported.
* Removed configurations specific to the deprecated board versions from the asset_tracker application.

## adp536x driver:
* Added buck discharge resistor configuration.

## modem_info library
* Architecture reworked to support a parameter storage module.
* Available data increased. Known bug issues removed.
* Extend modem_info with IMEI and IMSI.
* Modem info is now added as JSON object instead of strings.
* Extend modem_info with date and time information.

## Asset tracker application
* Switched to use the generic Cloud API.
* Added User Interface module to the application, to facilitate the use of buttons, leds, buzzer and NMOS transistors.
* Added cloud command decoder module which parses incoming json strings.
* Added an application reboot in case MQTT CONNACK is missing from the nRF Cloud server.
* Fixes a bug, where invalid RSRP values (not known / not detectable) were sent to the cloud.
* Added service info JSON to the device info shadow data.
* Added light sensor handling in the application.

## (new) Generic cloud API
Introduced a generic cloud API for the applications, with an implementation for the nRFCloud.

## nRF BLE Controller
* Updated to v0.3.0-2.prealpha
* Improved default static memory pool allocation.
The controller now determines its static memory pool size based on the maximum Link Layer packet length.
This is determined by:
  * The Kconfig macro BT_CTLR_DATA_LENGTH_MAX if BT_CTLR_DATA_LENGTH_MAX is defined.
  * Else, the minimum packet length which is 27B
The memory pool is large enough to facilitate one master and one slave link.

* Added support for connection intervals less than the standard minimum of 7.5 ms. Note that this a proprietary feature that is not BLE compliant.
This proprietary feature is named 'Low Latency Packet Mode (LLPM)'.

# nRF Connect SDK v1.0.0

## Enhanced ShockBurst
- Added support for nRF52811.

## (new) aws_fota library and sample
Added aws_fota library and sample which allows to perform Over-The-Air firmware update using AWS IoT Jobs service.

## (new) AT Command interface driver
Added AT Command interface that facilitates handling of AT Commands by multiple modules.

## Secure Partition Manager (SPM) library
Added random number secure service, providing access to the RNG hardware from the non-secure firmware.

## (New) secure_services sample
Demonstrates using the reboot and random number services.

## Asset tracker sample
The orientation detector now supports interrupt handling.

## (New) aws_jobs library
Added library which facilitates communication with the AWS IoT Jobs service.

## Non-Secure callable support in Secure Partition Manager (SPM) library 
* A secure_services module is made available over secure entry functions. This means:
  * secure_services.c resides in secure firmware (SPM)
  * secure_services.h declares functions that can be called from non-secure firmware.
* SPM now exposes secure entry functions by default.
* Added reboot as secure service. 
The reboot secure service will be called when the non-secure firmware calls sys_reboot()

## Download client
* Added IPv6 support, with fallback to IPv4.
* Added HTTPS support. The application must provision the TLS security credentials.
* Several improvements to buffer handling and network code.
* Library now runs in a separate thread.

## CoAP
nRF Connect SDK now uses upstream CoAP implementation. The `mqtt_simple` sample was rewritten to use the upstream library, and the downstream CoAP was removed.

## nrf_desktop application
* The nrf_desktop reference implementation is now in `applications/` and not in `samples/`
* The nrf_desktop configuration channel now allows data to be exchanged between device and host in both directions.

## http_application_update sample
Updated to use [fota_download](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/net/fota_download.html) library to download and install the update.

## (New) FOTA Download library
Added [library](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/net/fota_download.html) handling Firmware Over The Air (FOTA) downloads.

## PMW3360 driver

## Secure Partition Manager (SPM) library
* PWM0-3 added as non-secure

## BSD library
* Introduced a new header `bsdlib.h` to be used by the application to initialize and shutdown the library.
* Library initialization during system initialization (`SYS_INIT`) is now optional, and controlled via `Kconfig`. The default behavior is unchanged.
* Updated bsdlib to version 0.3.1

## Partition Manager updates

* [Static configuration](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/scripts/partition_manager/partition_manager.html#static-configuration)
* [Hex file merging](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/scripts/partition_manager/partition_manager.html#hex-files)

## nRF BLE Controller
Added support for the nRF BLE controller 0.2.0-prealpha. Includes drivers to access HCI, flash, clock control and entropy hardware.

## Crypto
Added [nrf_cc310_mbedcrypto](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrfxlib/crypto/nrf_cc310_mbedcrypto/CHANGELOG.html) library v0.8.0 (experimental release) to do hardware-accelerated cryptography using Arm CryptoCell CC310 in select architectures

## Documentation updates

* [Multi-image builds](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/ug_multi_image.html) (added) and [Partition Manager](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/scripts/partition_manager/partition_manager.html#partition-manager) (updated)
* [Nordic UART Service (NUS) shell transport library](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/shell/shell_bt_nus.html), [Bluetooth: NUS shell transport sample](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/bluetooth/shell_bt_nus/README.html), and [BLE Console](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/scripts/shell/ble_console/README.html#) (added)
* [GATT Battery Service (BAS) Client](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/bluetooth/services/bas_c.html) and [Bluetooth: Central BAS](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/bluetooth/central_bas/README.html) (added)


# nRF Connect SDK v0.4.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/doc/release-notes-0.4.0.html

# nRF Connect SDK v0.3.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/doc/release-notes-0.3.0.html
