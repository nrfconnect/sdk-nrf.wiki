This page lists issues that were discovered for nRF Connect SDK releases.
Also see the [release notes](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/release_notes.html) for the respective release.

# Known issues for nRF Connect SDK v1.3.1

* For nRF9160 DK v0.15.0, you must set the ``CONFIG_NRF9160_GPS_COEX0_STRING`` option to ``AT%XCOEX0`` when building the preprogrammed Asset Tracker to achieve the best external antenna performance.
