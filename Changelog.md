This page contains a log of changes that have been merged into the master branch since the last release, in reverse chronological order (latest changes first).

# `master` branch

- boards: `nrf52_pca63519` board files are removed
- west: Introduced the use of west in order to manage the nRF Connect SDK repositories
- nRF91: The previous `nrf9160_pca10090` is split into two boards, one for the secure (nrf9160_pca10090s) and one for the non-secure (nrf9160_pca10090ns) image. They both reside in the same board folder.
- nRF91: Deprecated the `nrf91` branch in https://github.com/NordicPlayground/fw-nrfconnect-zephyr in favor of `master`, which now supports the nRF9160 IC

# nRF Connect SDK v0.3.0

