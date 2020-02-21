This page contains a log of changes that have been merged into the master branch since the last release, in reverse chronological order (latest changes first).

# `master` branch

## `spm` library:
 * Disable SPM_SERVICE_PREVALIDATE since it requires the immutable bootloader.

## Immutable bootloader:
 * Fix bug so it works with nRF53 SPU flash regions.

## `serial_lte_modem` sample: 
 * Added AT#XCLAC and AT#XPING commands

## `aws_fota` library:
 * Switched from Zephyr's JSON parser to cJSON

## `bsdlib` library:
 * Added `NRF_EDOM` errno translation
 * Added `getaddrinfo` return value translation

## `at_notif` library:
 * Added protection against multiple initialization

## `at_cmd` library:
 * Added protection against multiple initialization

## `http_application_update` sample
 * Added support for `bsdlib` initialization at system startup

## `cloud` API:
 * Improved `cloud_connect` error handling.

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
