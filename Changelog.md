This page contains a log of changes that have been merged into the master branch since the last release, in reverse chronological order (latest changes first).

# `master` branch

## (new) cloud_client sample
 * The sample is intended to showcase the generic cloud API and its functionality.

## (new) https_client sample
 * Add https_client sample to show how to provision a TLS certificate and connect to a HTTPS server.

## download client
 * Added `CONFIG_DOWNLOAD_CLIENT_MAX_TLS_FRAGMENT_SIZE` to configure TLS fragment sizes independently.
 * Added support for non-default ports

## spm
 * Made NRF_REGULATORS and NRF_WDT peripherals NON-SECURE accessible by default
 * added RTC0, configured non-secure by default
 * Fixed bug where SPM tried to set the IRQ target state of P0 peripheral
## at_cmd
 * moved from /drivers to /lib
## lte_link_control
 * move from /drivers to /lib
## fprotect
 * move from /drivers to /lib
## flash_patch
 * move from /drivers to /lib
## adp536x
 * move from /drivers to /lib
## st25r3911b
 * move from /drivers to /lib
## nrf9160_gps
 * moved from /drivers to /drivers/gps
## gps_sim
 * moved from /drivers to /drivers/gps

## (new) AWS IoT Cloud library
* The library currently supports the following features:
  - TLS secured MQTT transmission protocol
  - Firmware-Over-The-Air (FOTA)

## liblwm2m_carrier 0.8.1
* New version of liblwm2m_carrier.

## Crypto
* Added low-level cryptographic test suite using NIST, RFCs and custom test vectors.
* Added nrf_cc310_mbedcrypto/nrf_cc310_platform library version 0.9.2:
 ** Fixes power-efficiency issues.
 ** Library adds experimental use of CryptoCell interrupt instead of busy waits.

## hw_cc310
* Added support for CryptoCell interrupt in driver.

## (new) modem_key_mgmt
* Library to provision security credentials to the nRF9160 modem, replaces bsdlib's `nrf_inbuilt_key` APIs.

## Immutable Bootloader
* nRF91: Move provision data (slot sizes/addresses, and public keys) to OTP.
* Implement invalidation of public keys.

## fw_info
* Restructure entire fw_info structure:
 ** Add field to invalidate the structure.
 ** Add Reserved fields for future use.
 ** EXT_APIs are now in a list at the end of the fw_info structure, instead of available behind a function call.
 ** EXT_APIs can be requested by adding a request structure to a list after the EXT_API list itself.
* EXT_API requests are now be checked against EXT_APIs by the bootloader before booting the image.
* Add two new allowed offsets for the struct: 0x0 and 0x1000 bytes.
* Rename ABIs to EXT_APIs.
* Remove `memeq()` in favor of regular `memcmp()`
* Rename `__ext_api()` to `EXT_API()` since names starting with '__' are reserved for the compiler.
* Add new configs `CONFIG_*_EXT_API_REQUIRED` and `CONFIG_*_EXT_API_ENABLED` for, respectively, users and providers of EXT_APIs.
* Rename firmware_size, firmware_address, and firmware_version to size, address, and version.

## Build system
* Fixed bug where user defined hex file was not included in merge operation.

## dfu_target
* dfu_target_mcuboot
    * Added settings as a way to store the write progress of an MCUboot style target upgrade allowing the progress to be persisted across an reboot.
* Fixed issue with `dfu_target_done` would printing out `unable to deinitialize dfu resource` when no target was initialized.

## FOTA Download
* Add optional progress event to call back so that the consumer of the library can be notified with the `number of bytes` which have been downloaded.
* Fixed issue where FOTA Download would continue downloading even if the `dfu_target_write` failed.

## AWS Fota
* Added resumption of jobs marked as `IN_PROGRESS` resulting in a more robust FOTA operation through AWS IoT Jobs.
* Added reporting of offset through the `statusDetails` field in an AWS IoT Job. This allows for tracking the progress of an FOTA operation more precisely.
* Removed unused `app_version` parameter from `aws_fota_init` function.
* Change in return meaning of `aws_fota_mqtt_evt_handler` where `0` now means success and no further handling and `1` means further processing is required by the `mqtt_evt_handler` which called `aws_fota_mqtt_evt_handler`. So the meaning of `1` and `0` has been reversed.

## nrf_cloud library
* Removed button/switch pairing method from nRF Cloud FSM.
* Added device config handling in the device shadow

## asset_tracker application
* Added high/low threshold configuration command handling for sensor data.
* Modified command format to match format used by nRF Cloud.
* Implemented receiving modem AT commands from the cloud and returning the modem's response.
* Implemented interval commands from cloud to device. Environmental and light sensors support changing the poll/send
interval from the cloud (terminal card).
* Replaced `printk` calls with logger subsystem calls.
* Added separate workqueue for the application, instead of using the system workqueue.

## (new) ZZHC library
* The library is required to connect to China Telecom network

## (new) Serial LTE Modem sample
* The Serial LTE Modem (SLM) project is an enhancement to at_client sample
  - support TCP/IP proprietary AT commands
  - support GPS proprietary AT commands
  - support communication to external MCU over UART
  - added sleep support for power saving

## FOTA Download
* Implement download retry mechanism in case of socket errors.

## nrf_desktop application
* Add ble_qos module for channel map maintenance

## Multi-Protocol Service Layer
MPSL (Multi-Protocol Service Layer) is a library of common services for single and multi-protocol implementations.
- Added MPSL 0.5.0-1.prealpha.

## Settings
- Reduced the default partition size for settings storage.

# nRF Connect SDK v1.1.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/1.1.0/nrf/doc/release-notes-1.1.0.html

# nRF Connect SDK v1.0.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/1.0.0/nrf/doc/release-notes-1.0.0.html

# nRF Connect SDK v0.4.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/0.4.0/nrf/doc/release-notes-0.4.0.html

# nRF Connect SDK v0.3.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/0.3.0/nrf/doc/release-notes-0.3.0.html
