This page contains a log of changes that have been merged into the master branch since the last release, in reverse chronological order (latest changes first).

# `master` branch

- samples: Added CoAP Client sample for nRF9160
- boards: `nrf52_pca63519` board files are removed
- west: Introduced the use of west in order to manage the nRF Connect SDK repositories
- nRF91: The previous `nrf9160_pca10090` is split into two boards, one for the secure (nrf9160_pca10090s) and one for the non-secure (nrf9160_pca10090ns) image. They both reside in the same board folder.
- nRF91: Deprecated the `nrf91` branch in https://github.com/NordicPlayground/fw-nrfconnect-zephyr in favor of `master`, which now supports the nRF9160 IC

## Documentation updates
- [Bluetooth connection context](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/bluetooth/conn_ctx.html#bt-conn-ctx-readme) (added)
- [DK Button and LED library](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/dk_buttons_and_leds.html#dk-buttons-and-leds-readme) (added)
- [nRF9160: Asset Tracker](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/applications/asset_tracker/README.html#asset-tracker) (updated)
- [Bluetooth: Peripheral HIDS mouse](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/bluetooth/peripheral_hids_mouse/README.html#peripheral-hids-mouse) (updated)
- [Bluetooth: Peripheral HIDS keyboard](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/bluetooth/peripheral_hids_keyboard/README.html#peripheral-hids-keyboard) (added)
- [Getting started](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/gs_installing.html) (updated for west)
- [nRF9160: Simple MQTT](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/nrf9160/mqtt_simple/README.html) (added)
- [NFC: Text Record](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/nfc/record_text/README.html) and [NFC: Writable NDEF Message](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/nfc/writable_ndef_msg/README.html) (added)
- [NFC NDEF libraries](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/nfc/ndef/nfc.html) (added)
- [nRF9160: nRF CoAP Client sample](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/nrf9160/coap_client/README.html) (added)
- [Bluetooth: Central HIDS](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/bluetooth/central_hids/README.html) (updated)
- [Event Manager library](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/event_manager.html) and [Event Manager sample](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/event_manager/README.html)  (added)
- [AT command parser](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/at_cmd_parser.html), [AT parameters](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/at_params.html), and [Modem information](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/modem_info.html) (added)
- [Download client](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/download_client.html) (added)
- [NFC Reader ST25R3911B](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/drivers/st25r3911b_nfc.html#st25r3911b-nfc-readme) and [NFC Tag Reader sample](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/nfc/tag_reader/README.html) (added)
- [Profiler library](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/profiler.html#profiler) and [Profiler sample](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/profiler/README.html) (added)
- [Testing with Unity and CMock](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/ug_unity_testing.html) (added)
- [GATT DFU SMP Service Client](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/bluetooth/services/dfu_smp_c.html#dfu-smp-c-readme) and [Central DFU SMP sample](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/bluetooth/central_dfu_smp/README.html) (added)
- [nRF9160: HTTP application update sample](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/nrf9160/http_application_update/README.html) (added)
- [LED Button Service (LBS)](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/include/bluetooth/services/lbs.html) (added)
- [Building and programming a sample application](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/gs_programming.html) (updated)
- [Modifying a sample application](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/gs_modifying.html) (added)
- [Partition Manager](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/ug_partition_manager.html) (added)

# nRF Connect SDK v0.3.0
See https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/doc/release-notes-0.3.0.html
